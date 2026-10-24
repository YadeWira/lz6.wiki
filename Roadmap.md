# Roadmap

> **Level numbers.** The measurements on this page use the seq level numbers of v1.6.11-pre. v1.6.12-pre renumbered them: the old `-N` is `-(N-2)` now for N >= 3 (old `-3` = `-1`, old `-15` = `-13`) and the old `-2` and `-1` are `--fast=1` and `--fast=2` (a smaller, slower fast tier now: 30.45% and 32.56% on Silesia). See [[Getting-Started]].

State at v1.6.15-pre (2026-10-24): levels `-1` and `-8` retuned, the last two (Silesia 28.33 / 25.42%, decode cycles +0.3% / -0.3%, encode 12-17% dearer; see [[Benchmarks]]); every level of the seq ladder has now been retuned since v1.6.12-pre. State at v1.6.14-pre (2026-10-23): levels `-9` to `-13` retuned too (Silesia 25.19 / 25.00 / 24.92 / 24.90 / 24.87%, decode cycles 0.1-0.8% lower, encode 8-22% dearer; see [[Benchmarks]]). State at v1.6.13-pre (2026-10-22): levels `-2` to `-7` retuned (Silesia 27.65 / 27.35 / 27.23 / 26.98 / 26.44 / 26.08%, decode cycles 0.4-1.5% lower, encode 1-24% dearer; see [[Benchmarks]]); everything else below is as of v1.6.12-pre (2026-10-19). Silesia `-13`: 24.98% at ~1,100 MB/s decode against the LZMA family's 22.9-23.0% at 88-124 MB/s (9-13x faster decode, a size about 2 points, 8-9%, larger); zpaq -m5 18.45% decodes at 0.35 MB/s; RAR -m5 25.07%. See [[Benchmarks]]. The text below, from "State at v1.6.11-pre" on, keeps that release's numbers and level numbers.

State at v1.6.11-pre. Silesia L15: 25.12% at ~1,129 MB/s decode; zstd -19: 24.96% at ~807 MB/s (one idle pinned core, one session, 2026-10-09). lz6 now decodes 1.1-1.4x faster than zstd at the same ratio from level 2 up and still encodes slower (0.57-0.86x the speed, 3.8x slower at the top); zstd keeps the fast end (zstd -1 decodes 1.16x faster than lz6 -1) and lz6 leads where its transforms apply (see [[Benchmarks]] and `bakeoff/SINGLE_THREAD_STUDY.md`).

## Done

- **v1.6.15-pre (2026-10-24), levels -1 and -8 retuned** (encoder only: no format change, no decoder change): `-1` searches the 16 slots of its row (was 8) and probes the repeat offsets like `-2` and `-4`, and stays greedy (lazy makes sao 2.6% larger); `-8`'s tree takes 64-byte matches as sufficient (was 48) and its 3-byte hash has 14 bits (was 16). Silesia 28.77% -> 28.33% and 25.55% -> 25.42%; the only larger file is sao at `-1` (+0.08%, 4.1 KB). The gate's level lists now include `-8`. See `NEWS`.
- **v1.6.14-pre (2026-10-23), levels -9 to -13 retuned** (encoder only: no format change, no decoder change): the optimal parser's tree takes matches of 64 / 128 / 256 bytes as sufficient (was 48 and 64), its 3-byte hash has 12 bits (was 16), `-10` searches 48 candidates (was 64); the refinement passes stay (the text files need them). Silesia 25.33% -> 25.19%, 25.09% -> 25.00%, 25.01% -> 24.92%, 24.99% -> 24.90%, 24.98% -> 24.87%; the only larger file is sao (by 4-18 bytes). See `NEWS`.
- **v1.6.13-pre (2026-10-22), levels -2 to -7 retuned** (encoder only: no format change, no decoder change): rep1/rep2 probes in the row parser at `-2` and `-4` (a 16-bit charge keeps the decode from slowing), 16 candidates at `-2`, 32 at `-3`, 16 chain candidates at `-5`, 10 tree searches at `-6` and `-7`. Silesia 28.09% -> 27.65%, 27.45% -> 27.35%, 27.32% -> 27.23%, 27.21% -> 26.98%, 26.90% -> 26.44%, 26.60% -> 26.08%; AIT -0.0% to -0.2%. Larger by up to 0.104% on a few files (x-ray at `-4`, sao). See `NEWS`.

- **v1.6.12-pre (2026-10-19), levels renumbered, fast tier, level guard, delta lanes:** the seq levels are `-1`..`-13` plus `--fast[=N]` (the old `-N` is `-(N-2)`, same bytes); the fast tier gets 2-way buckets, rep1/rep2 probes and 2-3 indexed positions per match end (Silesia 33.09% -> 32.56% and 31.58% -> 30.45%, encode 21-24% slower, decode 3.4-3.5% fewer cycles); a level guard keeps the upper levels from losing to level 1 on small-alphabet data (AIT A -4% to -5.4%, decode cycles -22% to -54%); byte-plane lanes may be coded as byte deltas (a format extension: `mr` -5.7% from level 2, `x-ray` -2.2% at `-13`, both decode faster); Silesia `-13` 25.12% -> 24.98%. Three AIT files grew by 24-507 bytes (the lanes and the guard's fallback use the polished fast parser). See `NEWS` and [[Benchmarks]].

- **Decoder rewrite 2, tight extra-bit widths, two memory-safety fixes (v1.6.11-pre):** the seq decoder runs 143-163 instructions per sequence instead of 232-278 (level 3), decode cycles -34..-42% size-weighted over Silesia + AIT with byte-identical streams, no file slower; the length codes' extra-bit widths are log2 of the code step (format change, -0.2..-0.3% bytes, no file larger); an oversubscribed Huffman header and a block ending right after its literals no longer read or write out of bounds. See [[Decoder Internals]] and `NEWS`.

- **Seq v2 (v1.6.4-pre):** tANS for ll/ml/of in one backward bitstream, one refill per sequence, bulk literal decode, prefetch 16 sequences ahead.
- **Entropy-priced optimal parser and a monotonic level ladder (v1.6.5-pre).**
- **Offset low bits in the entropy coder (v1.6.6-pre):** -1.1% on Silesia, mostly binary files.
- **Fast-level encode (v1.6.6-pre):** L1-3 ~2.5x faster.
- **Decode stage A (v1.6.7-pre):** rich 8-byte tANS entries and a branchless fill/steady/drain loop, -5% cycles.
- **Multithreaded command line (v1.6.10-pre):** `-T#`, no format change; compression of the seq levels and decompression of every codec run blocks on an ordered pool, output identical to one thread. Silesia.tar at 16 threads: -9 5.0x, -5 3.9x, -3 3.6x, -1 2.3x; decode 445 -> 1,100-1,580 MB/s. See [[Benchmarks]].
- **x86 branch filter, 32-slot rows, better plane lanes (v1.6.9-pre):** ooffice 44.4% -> 38.2%, Silesia L15 25.46% -> 25.20%.
- **4-stream Huffman literals, length-limited Huffman, single-pass L1-L2 (v1.6.8-pre):** decode -10..-14% cycles, L1 174 / L2 144 MB/s encode.
- **Row-hash match finder for L3-L5 (v1.6.7-pre):** same or better ratio than the chain parsers at up to 2x the encode speed; literal-mode choice made decode-aware (Huffman wins near-ties with order-1).

## Decode speed

**The structural gap of 2026-10-02 is closed (v1.6.11-pre).** The measured gap to zstd was instruction count, not IPC: 230-290 instructions per sequence against zstd's 130-160, 71 of the 238 in the hot loop being stack loads and stores. The decoder was rewritten (no format change): the stage-B fast path with zstd's three tests, the last sequence peeled out of the loop, a negated-position bit reader with `bzhi` in the BMI2 clone, SSE2 plane merge, the Huffman 4-stream lockstep loop, a 64-sequence prefetch lead. Result at level 3 (xml / dickens / samba): 253 / 232 / 278 -> 163 / 143 / 163 instructions per sequence; decode cycles -38.2% / -40.9% / -38.1% / -37.8% at levels 1 / 3 / 8 / 15 (size-weighted, Silesia + AIT, no file slower). Details, what each step bought and what was tried and dropped: [[Decoder Internals]].

**What is left:**
- zstd -1 (34.55%) still decodes 1.16x faster than lz6's first level of v1.6.11-pre (33.09%; v1.6.12-pre's `--fast=2` is 32.56%), and lizard -30/-49 decode 1.1-1.2x faster at their ratios.
- Not tried: a NEON or other non-x86 specialisation (the plane merge has SSE2 and the sequence/Huffman loops BMI2 clones only; ARM64 runs the portable code, verified under qemu-user for correctness, never timed), an assembler decoder (uf-lzma2's assembler LZMA decoder gains 36-48% over its C one), a hand-scheduled stage A.
- Dropped after measuring: forward LSB bitstream, unit-record tables, AVX2 lanes, hot/cold stage-A split, a run-time prefetch depth, the unconditional 2 x 16 B match copy, compiler flags and PGO (see [[Decoder Internals]]).

## Ratio against the LZMA family and zpaq

**Where the bytes are** (lz6 -13 against xz -9, Silesia, v1.6.12-pre): sao +15%, mozilla +15%, samba +12%, mr +12%, xml +10%, osdb +9%, nci +3% (+21% against fast-lzma2/uf-lzma2: 5.33% against 4.4%), dickens/webster/reymont +2..5%; lz6 is ahead on ooffice and AIT E and F. zpaq -m5 beats every LZ on every file. RAR -m5 beats lz6 on mr, x-ray, mozilla, ooffice, samba, xml and AIT H.

**Candidates, in the order I would try them:**
- **Entry tier.** At v1.6.14-pre `-1` was 4% bigger than `xz -1` overall but 30-35% bigger on text, XML and code (v1.6.15-pre took it from 28.77% to 28.33% on Silesia: 16 candidates per row and the rep probes; those two ratios were not measured again). Levels `-2` to `-7` were retuned in v1.6.13-pre; the row parser saturates near 27.2% whatever the candidates or the depth, so the next step there is not a parameter. A per-block greedy-or-lazy guard (-0.4 points, about +20% encode time, no `sao` regression expected) was measured; lazy matching at level 1 alone makes `sao` +2.6% worse, and a 32-slot row at `-1` (28.27%, or 28.12% with the rep probes) costs +21% to +28% encode cycles.
- **Record and column data** (`sao`, `osdb`, `mozilla`, `mr`): LZMA's position contexts (lc/lp/pb) are where the gaps are. A literal context of (position mod 28, the byte 28 back) would code `sao`'s literals 10% smaller, 6.6% of the file, but the literals are decoded before the sequences that tell their positions: it needs a decoder that interleaves the two. Stride-N splits of record data and 2D predictors were measured and are worse.
- **Lane parser.** The byte-plane lanes always use the polished fast parser, which cost three AIT files a few bytes: trying both the old and the new parser per lane and keeping the smaller is an encoder-only fix (no format change) that would make v1.6.12-pre's numbers never worse than v1.6.11-pre's.
- **Seeding the optimal parse** with the level-1 parse (the HC engine reaches 687,515 on AIT A at the top level, against 691,853 now).
- **Per-file ladder inversions** that the guard does not address (old L7 -> L8 on nci +4.5%, osdb +3.8%, webster +1.9%).

## Ratio (v1.6.11-pre numbers)

- **The remaining Silesia losses to zstd -19** (lz6 -15 against zstd -19, v1.6.11-pre): samba (19.43 vs 18.04%), xml (9.34 vs 8.47%), mr (32.71 vs 31.16%), nci (5.33 vs 4.96%), mozilla (30.14 vs 29.41%), sao (69.90 vs 68.95%), reymont (20.86 vs 20.35%), dickens (28.29 vs 27.96%). lz6 is ahead on ooffice (38.15 vs 42.18%, the x86 filter), x-ray (55.80 vs 60.53%) and webster (20.61 vs 20.93%), and level with osdb (30.71 vs 30.74%).
- **Candidates:** a literal model guided by the match byte (LZMA-style "matched literals" as a new coder, not a mode); a separate 4-bit align state for offsets (measured offline as close to the joint 3-bit symbol, so a small gain at best).
- **Refuted** (see `bakeoff/COMPETITORS.md` and NEWS): order-1 gate changes, window caps, entropy prices in the L4-10 heuristic parsers, bucket "slots" for offsets.
- **Single block vs per file:** LZ6S3 segmentation recovers only part of the ~5% gap on Silesia.tar.

## Multithreading: what is left

- **Level 1 is bound by the main thread** (~270 MB/s): reading, the LZ6S3 segmentation scan, XXH32 over the input, and the copy into the slot. Candidates: read straight into the slot buffers, hash on its own thread, histogram of the next window ahead of the cut decision.
- **The speed-up is bounded by the biggest block.** The default B7 makes segments of tens of MB; splitting a block in two parallel halves would cost ratio, so for now the user picks `-B4`/`-B5`. A cheaper trade: cut earlier only when `-T` is set and say so.
- **`--hc` stays on one thread** because `LZ6HC_init` keeps the hash table of the previous block (the bytes depend on the context that compresses a block). Clearing it would change the frozen HC output that zpaq-std vendors.

## Encode speed

- **L1-L2** (single-pass, 144-174 MB/s): ~45% of the time is the parser, ~40% the entropy stage (histograms, Huffman and tANS writers). zstd -1 is still 2x faster. x-ray lost 0.47 points at L15 in v1.6.9-pre because its byte-plane lanes use the level-1 parser (the polished parser of v1.6.12-pre gives it back 0.8%, and the delta lanes another 2.2% at `-13`).
- **The row hash saturates near L5's ratio** with 16-slot rows; 32-slot rows (or a second, long-match hash) could take over L6-L7, which still use the chain parser (~15-20 MB/s).
- **The gap to zstd** is larger than "zstd -1 is faster at a worse ratio": zstd -3 is smaller than lz6 -1/-2 at the same encode cost (Silesia 31.21% against 33.16%/31.65%), and zstd -6/-7 are ~1.3-1.7x cheaper to encode than lz6 -3/-4 at a similar ratio. Measured causes (one thread, cycles around the compress call): lz6 -1 costs 1.6-2.7x the cycles of zstd -1 (1.4-1.6x the instructions, IPC 1.5-1.9 against 2.1-2.7); its last-level-cache misses per input byte are ~100x zstd -1's (0.029 against 0.0003: lz6's hash tables are far bigger than zstd's level-1 table); and 8-10% of its time at level 1 (5.6% at level 3) is the kernel zeroing the fresh buffers of every call, which a context that reuses its workspace between blocks would avoid.
