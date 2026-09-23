# Decoder Internals

The seq decoder (`decode_normal` in `lib/entropy/lz6seq.c`) runs in three phases per block. Each phase is shaped by what the profiler showed, not by symmetry with the encoder.

```
 1. tables + symbol streams    ll/ml/of rANS  ──► three byte arrays (sc each)
                               top-8 streams  ──► one byte array per offset bucket
 2. literals                   whole literal stream ──► padded buffer (raw: used in place)
 3. sequence pipeline          stage A: symbols + bits ──► (ll, ml, offset), prefetch source
                               stage B: 16 sequences later, copy literals + match
```

## Phase 1: rANS symbol streams

The three streams are decoded **interleaved**: three independent state chains per iteration give the core parallel work.

- **Branch-free renorm.** A valid rANS state needs at most 2 bytes of renormalisation per symbol (`x ≥ 2^16` and `f ≥ 1` keep the advanced state ≥ 16). The decoder therefore picks 0, 1 or 2 bytes arithmetically instead of looping. The loop body carries no bounds checks: it runs in blocks of `(bytes left) / 2` symbols, and only the stream tail goes through the checked path.
- **Cache-resident tables.** A table entry is 4 bytes, `{uint16 f, uint16 off}`, and the symbol comes from a separate 1-byte array at the same index. The two loads are independent, and a 4096-slot table takes 16KB + 4KB, so it stays in L1. The previous 12-byte entry spilled to L2.
- **`L_bits ≤ 12`.** The encoder caps table precision at 12 bits, so every table takes that layout. The old 14/16-bit tables cost 5-6% decode speed for a 0.01-0.03% size gain.

## Phase 2: literals in bulk

All literals are decoded into a buffer padded by 32 bytes before the sequence loop. The previous decoder produced them in per-sequence chunks of 1-4 bytes, reloading the coder state each time.

- **Huffman** uses a *two-symbol* lookup table: when the code at the head of the window leaves room for a second complete code inside the `k`-bit index, one lookup emits both (like zstd's HUF X2). A 64-bit window holds ≥ 57 valid bits, which is enough for 4 lookups (up to 8 literals) per load.
- **FSE order-0 / order-1** use the same budgeted, branch-free renorm as phase 1.
- **Raw literals** are copied straight from the input block.

## Phase 3: two-stage sequence pipeline

**Stage A** turns symbols and bits into `(ll, ml, offset)`:
- The bit readers are 64-bit LSB-first with one refill per sequence.
- The rep stack is updated here.
- Stage A never reads the output. It tracks the future output position and **prefetches the match source (2 cache lines) 16 sequences ahead**. With a 32MB window, far matches otherwise miss every cache level one at a time.

**Stage B** executes a sequence:
- Literals are copied with 16-byte moves when both the output and the literal source have 16 bytes of slack.
- Matches are copied with 16-byte moves when the offset is ≥ 16. Offsets 1-15 use the `overlapCopy8` spread (zstd's technique) and then 8-byte moves.
- Near the end of the output buffer, exact-length copies take over. The decoder never writes past the declared size, even with `dstCap == isize`.

Truncated bitstreams feed zero bytes and count them. Consuming a phantom bit fails the block after the loop: same result as the old per-field check, without a branch per field.

## Where the time goes now

These figures were measured with rdtsc per phase on Silesia L15, Xeon E5-2697A v4 (TSC ticks, not core cycles):

| phase | TSC/sequence |
|---|---:|
| symbol streams | ~30 |
| top-8 streams | ~5 |
| literals | ~16 |
| sequence pipeline | ~75 |

The remaining gap to zstd (~4 cycles/byte against lz6's ~9-10) is mostly structural:
- rANS with a multiply on every symbol, against zstd's table-only tANS.
- Three single-state streams.
- 25 separate top-8 streams.
- Single-stream Huffman.

Closing it means format changes; see [[Roadmap]].

## Safety

Every length, offset and stream bound is still validated. The decoder is gated by:
- round-trip under ASAN + UBSan with exact-size output buffers (AIT and Silesia, all literal modes, plane blocks);
- mutation fuzzing of valid streams (bit flips, truncation, garbage runs, header corruption);
- the repository fuzzers `bench_seq --fuzz` (raw streams) and `--ffuzz` (frames through `LZ6F_decompress`).

See [[Development]].
