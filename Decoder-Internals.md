# Decoder Internals

The seq decoder (`decode_normal` in `lib/entropy/lz6seq.c`) runs in three phases per block. Each phase is shaped by what the profiler showed, not by symmetry with the encoder.

```
 1. tables                     three tANS decode tables (ll / ml / of)
 2. literals                   whole literal stream ──► padded buffer (raw: used in place)
 3. sequence pipeline          stage A: one backward bitstream ──► (ll, ml, offset), prefetch source
                               stage B: 16 sequences later, copy literals + match
```

## Phase 1: tables

Since seq v2 the ll/ml/of symbols are **table ANS** (zstd FSE-style): a symbol costs one table load plus a bit read, with no multiply. Since v1.6.7-pre each 8-byte entry is `{next state, nbBits, nbExtra, base}` (zstd's seqSymbol): the entry already holds the field's base value and its extra-bit count, so a field is `base + read(nbExtra)` with no further table lookups or per-symbol branches (rep codes are flagged in `base`). The encoder defaults to LL/ML tables of 2^10 entries and offsets of 2^11, 32 KB in total, so they stay in L1.

## Phase 2: literals in bulk

All literals are decoded into a buffer padded by 32 bytes before the sequence loop. The previous decoder produced them in per-sequence chunks of 1-4 bytes, reloading the coder state each time.

- **Huffman** uses a *two-symbol* lookup table: when the code at the head of the window leaves room for a second complete code inside the `k`-bit index, one lookup emits both (like zstd's HUF X2). A 64-bit window holds ≥ 57 valid bits, which is enough for 4 lookups (up to 8 literals) per load.
- **FSE order-0 / order-1** (range ANS) renormalise branch-free: a valid state needs at most 2 bytes per symbol, so blocks of `(bytes left)/2` symbols run unchecked and only the stream tail is checked.
- **Raw literals** are copied straight from the input block.

## Phase 3: two-stage sequence pipeline

**Stage A** reads one sequence from the bitstream:
- It takes the three table entries for the current states. Those entries give every bit the sequence will read (offset residual, ml and ll extras, three state updates), so **one branch-free refill** covers them. The checked refill runs only within 24 bytes of the stream start, or when a sequence needs more than 56 bits.
- The rep stack is updated here.
- Stage A never reads the output. It tracks the future output position and **prefetches the match source (2 cache lines) 16 sequences ahead**. With a 32MB window, far matches otherwise miss every cache level one at a time.

Stage A and stage B run as fill (15 sequences read), steady state (one read and one executed per iteration, no scheduling branch, as in zstd's prefetch loop), then drain.

**Stage B** executes a sequence:
- Literals are copied with 16-byte moves when both the output and the literal source have 16 bytes of slack.
- Matches are copied with 16-byte moves when the offset is ≥ 16. Offsets 1-15 use the `overlapCopy8` spread (zstd's technique) and then 8-byte moves.
- Near the end of the output buffer, exact-length copies take over. The decoder never writes past the declared size, even with `dstCap == isize`.

A truncated or corrupt bitstream reads into the zero padding instead of out of bounds. After the loop the decoder checks that exactly the stream's bits were consumed, and fails the block otherwise; there is no per-field check.

## Where the time goes now

Measured on Silesia L15, seq v2 (Xeon E5-2697A v4):
- **Literals:** 16%.
- **Stage A (reading sequences):** ~65%.
- **Copies:** the rest.

**BMI2.** On x86-64 (GCC/clang) the decode body is compiled twice, the second time with `target("bmi2")`, and picked per call with `__builtin_cpu_supports`. Bit reads are variable-count shifts: they cost 3 uops as `shl/shr %cl` and 1 as `shlx/shrx`. This gives -4..5% cycles. The Huffman decoder did not gain from the same treatment.

The decoder runs at IPC ~2.5 with few branch misses. Two measurements show where the limit is:
- Splitting the sequences into two interleaved bitstreams was 6.5% *slower* (more instructions and register pressure).
- Reading all of a sequence's bits in one go cut instructions by 9% but *added* 4-6% cycles, because it lengthens the dependency chain from one sequence's state to the next table load.

So the loop is bound by instruction count **and** by the state-to-load latency chain; what helps is removing work that is not on that chain (the rich entries above). See [[Roadmap]].

## Safety

Every length, offset and stream bound is still validated. The decoder is gated by:
- round-trip under ASAN + UBSan with exact-size output buffers (AIT and Silesia, all literal modes, plane blocks);
- mutation fuzzing of valid streams (bit flips, truncation, garbage runs, header corruption);
- the repository fuzzers `bench_seq --fuzz` (raw streams) and `--ffuzz` (frames through `LZ6F_decompress`).

See [[Development]].
