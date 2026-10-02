# Roadmap

State at v1.6.10-pre. Silesia L15: 25.20% at ~668 MB/s decode; zstd -19: 24.96% at ~756 MB/s. On one thread zstd's ladder is ahead of lz6 over most of the range, and lz6 leads only where its transforms apply (see [[Benchmarks]] and `bakeoff/SINGLE_THREAD_STUDY.md`): the measured causes are below.

## Done

- **Seq v2 (v1.6.4-pre):** tANS for ll/ml/of in one backward bitstream, one refill per sequence, bulk literal decode, prefetch 16 sequences ahead.
- **Entropy-priced optimal parser and a monotonic level ladder (v1.6.5-pre).**
- **Offset low bits in the entropy coder (v1.6.6-pre):** -1.1% on Silesia, mostly binary files.
- **Fast-level encode (v1.6.6-pre):** L1-3 ~2.5x faster.
- **Decode stage A (v1.6.7-pre):** rich 8-byte tANS entries and a branchless fill/steady/drain loop, -5% cycles.
- **Multithreaded command line (v1.6.10-pre):** `-T#`, no format change; compression of the seq levels and decompression of every codec run blocks on an ordered pool, output identical to one thread. Silesia.tar at 16 threads: -9 5.0x, -5 3.9x, -3 3.6x, -1 2.3x; decode 445 -> 1,100-1,580 MB/s. See [[Benchmarks]].
- **x86 branch filter, 32-slot rows, better plane lanes (v1.6.9-pre):** ooffice 44.4% -> 38.2%, Silesia L15 25.46% -> 25.20%.
- **4-stream Huffman literals, length-limited Huffman, single-pass L1-L2 (v1.6.8-pre):** decode -10..-14% cycles, L1 174 / L2 144 MB/s encode.
- **Row-hash match finder for L3-L5 (v1.6.7-pre):** same or better ratio than the chain parsers at up to 2x the encode speed; literal-mode choice made decode-aware (Huffman wins near-ties with order-1).

## Decode speed: the structural gap

**Measured 2026-10-02** (counters around the decode loop only; `bakeoff/SINGLE_THREAD_STUDY.md`): the gap to zstd is instruction count, not IPC. lz6 runs 230-290 instructions per sequence whatever the sequence length (zstd: 130-160) for about the same number of sequences, at a higher IPC (3.1-3.8 against 2.7-3.4). Of the 238 instructions in the hot loop of `decode_normal` (dickens, level 3) 71 are loads and stores to the stack: the three tANS states, the table pointers, the bit accumulator, and the 3 stores + 3 loads per sequence of the 16-entry ring between stage A and stage B. Only 10 are branches. So the lever that moves every level is cutting register pressure / fusing the two stages (estimated -10 to -35% instructions, not measured); piecemeal tweaks have failed so far. A smaller lever that is measured: a fixed price per sequence in the optimal parser (levels 8-15), which trades ratio for decode time: on Silesia -3% to -9% decode cycles for +0.2% to +3% size, and on AIT 8% faster *and* 0.5% smaller at 4 bits (branch `decode-bias`, not released).

The seq decoder is instruction-bound (IPC ~2.5, ~310 instructions per sequence including literals and copies). Two interleaved sequence bitstreams were tried and measured 6.5% slower. Gains now mean fewer instructions per sequence:

| idea | what changes | expected effect | ratio risk |
|---|---|---|---|
| **Leaner stage A** | fewer table loads / branches per sequence (pack ll/ml extra-bit counts into the tANS entries, one combined state update) | stage A is ~65% of decode time | none (decoder only) |
| **4-stream Huffman literals** | literal stream split in 4 (zstd HUF 4X) | literal phase faster on Huffman blocks | ~6-byte jump table per block |
| **Fused single pass** | decode sequences inline instead of materialising symbol arrays | less memory traffic on large blocks | none |

Each needs the usual gates (round-trip, ASAN/UBSan exact-size fuzz, ratio on AIT and Silesia) and a `NEWS` entry if it breaks the format.

## Ratio

- **The remaining Silesia losses to zstd -19** (lz6 -15 against zstd -19, v1.6.9-pre): samba (19.50 vs 18.04%), xml (9.48 vs 8.47%), mr (32.90 vs 31.16%), nci (5.53 vs 4.96%), mozilla (30.20 vs 29.41%), sao (69.90 vs 68.95%), reymont (20.88 vs 20.35%), dickens (28.29 vs 27.96%). lz6 is ahead on ooffice (38.18 vs 42.18%, the x86 filter), x-ray (55.85 vs 60.53%) and webster (20.67 vs 20.93%).
- **Candidates:** a literal model guided by the match byte (LZMA-style "matched literals" as a new coder, not a mode); a separate 4-bit align state for offsets (measured offline as close to the joint 3-bit symbol, so a small gain at best).
- **Refuted** (see `bakeoff/COMPETITORS.md` and NEWS): order-1 gate changes, window caps, entropy prices in the L4-10 heuristic parsers, bucket "slots" for offsets.
- **Single block vs per file:** LZ6S3 segmentation recovers only part of the ~5% gap on Silesia.tar.

## Multithreading: what is left

- **Level 1 is bound by the main thread** (~270 MB/s): reading, the LZ6S3 segmentation scan, XXH32 over the input, and the copy into the slot. Candidates: read straight into the slot buffers, hash on its own thread, histogram of the next window ahead of the cut decision.
- **The speed-up is bounded by the biggest block.** The default B7 makes segments of tens of MB; splitting a block in two parallel halves would cost ratio, so for now the user picks `-B4`/`-B5`. A cheaper trade: cut earlier only when `-T` is set and say so.
- **`--hc` stays on one thread** because `LZ6HC_init` keeps the hash table of the previous block (the bytes depend on the context that compresses a block). Clearing it would change the frozen HC output that zpaq-std vendors.

## Encode speed

- **L1-L2** (single-pass, 144-174 MB/s): ~45% of the time is the parser, ~40% the entropy stage (histograms, Huffman and tANS writers). zstd -1 is still 2x faster. x-ray lost 0.47 points at L15 because its byte-plane lanes now use the level-1 parser: lanes could use their own setting.
- **The row hash saturates near L5's ratio** with 16-slot rows; 32-slot rows (or a second, long-match hash) could take over L6-L7, which still use the chain parser (~15-20 MB/s).
- **The gap to zstd** is larger than "zstd -1 is faster at a worse ratio": zstd -3 is smaller than lz6 -1/-2 at the same encode cost (Silesia 31.21% against 33.16%/31.65%), and zstd -6/-7 are ~1.3-1.7x cheaper to encode than lz6 -3/-4 at a similar ratio. Measured causes (one thread, cycles around the compress call): lz6 -1 costs 1.6-2.7x the cycles of zstd -1 (1.4-1.6x the instructions, IPC 1.5-1.9 against 2.1-2.7); its last-level-cache misses per input byte are ~100x zstd -1's (0.029 against 0.0003: lz6's hash tables are far bigger than zstd's level-1 table); and 8-10% of its time at level 1 (5.6% at level 3) is the kernel zeroing the fresh buffers of every call, which a context that reuses its workspace between blocks would avoid.
