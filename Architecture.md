# Architecture

lz6 has three compression engines inside one frame format: the classic HC codec, the seq engine and, since v2.2.0, hc v2. In a seq frame every block picks between seq, light-LZ and raw; an hc v2 frame holds only hc v2 blocks.

```
             ┌──────────────────────────── .lz6 frame ────────────────────────────┐
 input ──►   │ block 1: seq  │ block 2: light-LZ │ block 3: raw │ block 4: seq ... │
             └────────────────────────────────────────────────────────────────────┘
                 LZ6S2: codec chosen per block      LZ6S3: blocks cut at content shifts
```

## Engine 1: classic HC codec (`--hc1`, `-0`)

Until v2.1 this was `--hc`.

This is the LZ5-lineage byte-wise LZ77:
- Offsets up to 2^24 - 1 (LZ5: 2^22, LZ4: 2^16).
- `MINMATCH = 3`.
- Four offset codewords: 1-byte 10-bit, 2-byte 16-bit, 3-byte 24-bit, and a 1-byte "repeat last offset".

It has no entropy stage. Decode runs at ~1 GB/s. Frame magic `0x184D2206` (LZ4 = `...04`, LZ5 = `...05`). Specified in `lz6_Block_format.md` and `lz6_Frame_format.md`.

## Engine 2: seq (levels 1-15 and --fast)

> The level numbers of this section are those of v1.6.12-pre to v1.7.1, when each parser was tuned. v2.0.0 shifted the ladder: most levels run the parser of the level below. The current parameters are in [[Getting-Started]].
>
> Levels **14 and 15** (v2.2.0) keep the same match finders but write an **adaptive block**: a raw LZMA1 stream whose dictionary is the block itself. It replaces the entropy stage described below and decodes at LZMA speed.

A match finder and parser produce a list of *sequences* (`literal length`, `match length`, `offset`). Each group of levels uses a different one:

| levels | match finder / parser |
|---|---|
| `--fast=1`, `--fast=2` (rows 2 and 1) | single-pass fast parser (zstd "fast"-style): hash buckets of two slots (the longest verified candidate wins), a repeat-offset check (`--fast=1` also probes rep1/rep2 right after a match), an accelerating step through literal runs, and 2-3 positions indexed at each end of every match; sequences go straight into the block |
| 1-4 (rows 3-6) | **row hash** (zstd 1.5-style): the hash picks a row of 16 recent positions (32 from level 3) with 8-bit tags; one SSE2 compare finds the tag hits, so one cache miss yields up to 16 candidates. Level 1 is greedy (16 candidates since v1.6.15-pre, 8 before), levels 2-4 lazy (level 2: 16 candidates; level 3: 32-slot rows, 32 candidates; level 4 the same plus rep probes); rep0 is checked first, candidates are ranked by `4*length - log2(offset)`. **Rep probes** (levels 2 and 4 since v1.6.13-pre, level 1 since v1.6.15-pre): rep0, rep1 and rep2 one byte ahead and inside the lazy steps, and the three at the position itself (a match with no literal before it); a rep1/rep2 match is charged 16 bits against rep0 and new offsets because the decoder's offset history takes more cycles on them |
| 5 (row 7) | hash chains, "lowest price" parser: the best chain match and a wider overlapping one are compared by the cost of coding them, 16 candidates (8 before v1.6.13-pre: deeper chains give longer matches and fewer sequences) |
| 6-13 (rows 8-15) | binary tree with the optimal (DP) parser (10 searches at levels 6-7 since v1.6.13-pre, 16 and more from level 8; the sufficient length, the match length from which the parser stops looking for something better, is 48 at levels 6-7, 64 at levels 8-9 (level 8 since v1.6.15-pre), 128 at levels 10-12 and 256 at level 13 since v1.6.14-pre, and the tree's 3-byte hash has 12 bits from level 9, 14 at level 8 since v1.6.15-pre and 16 at levels 6-7), priced with the costs the seq coder will charge, taken from a cheap pre-parse's statistics |

**Level guard (levels 1-13).** On data whose literals are already cheap and whose matches are short (protein: 21 symbols, any small alphabet with little structure) the row and optimal parsers took thousands of 3-5 byte matches that save about 12 bits and cost about 16, and the output of the upper levels came out up to 16% larger than level 1's (the optimal parser prices a match with the statistics of an earlier parse, so once short matches dominate they look cheap and the next parse repeats them). A block of at least 4 KB whose first 64 KB have an entropy of 2.5 bits or more and whose matches net-save less than 25% is parsed once more with the fast parser, and the cheaper of the two, by ideal size, is kept; every other block pays nothing. AIT A: -4.4% to -5.4% at the upper levels and 52-59% fewer decode instructions.

The sequences are entropy-coded:

| field | coding |
|---|---|
| literal length, match length | log-bucket code (36 symbols) as table-ANS states + raw extra bits |
| offset | exact code for 1..31; above, the log2 bucket **plus the low 3 bits** (alignment of structured data); or a repcode (rep0/1/2). All **folded into one alphabet**; the bits between are raw |
| literals | best of raw / Huffman / FSE order-0 / FSE order-1 (16 or 256 contexts), chosen per block |

Since seq v2 the three sequence symbols are **table ANS** (zstd FSE-style) and share one backward bitstream with all their extra bits. The literal coders ("FSE" order-0/order-1 in this codebase) are **range ANS**: 32-bit state, lower bound `2^16`, byte-wise renormalisation, `L_bits` ≤ 12.

Before LZ parsing, a block may take one of these special paths:
- **PRNG regeneration**: output of glibc `random()` is detected and stored as its 2-byte seed (AIT file D: 2MB → 7 bytes).
- **x86 branch filter** (BCJ): code-like ranges have their CALL/JMP displacements turned into absolute addresses before matching (and back after decoding), where a trial compression says it pays. ooffice -14%, AIT H -4.6%; data that is not x86 is untouched.
- **Byte-plane transform**: interleaved 16/32-bit data (floats, images) is split into 2 or 4 lanes. Each lane is compressed on its own (seq, pure Huffman or raw) when that beats the normal pass, and from level 2 up a lane may be coded as byte deltas first (v1.6.12-pre: `mr` -5.7%, `x-ray` -2.2%, both decode faster). Lanes are compressed with the single-pass fast parser (the polished one of v1.6.12-pre) and, from level 2 up, also with the row hash, keeping the smaller.

See [[Seq Stream Format]] for the exact byte layout and [[Decoder Internals]] for how it is decoded fast.

## Engine 3: hc v2 (`--hc`, v2.2.0)

A byte-aligned LZ block made for decoding speed, with no entropy stage. Reference: [lz6_HC2_format.md](https://github.com/YadeWira/lz6/blob/master/lz6_HC2_format.md); API: `lib/lz6hc2.h`; sources: `lib/hc2/`.

- **Split streams.** A block (at most 16 MiB) is made of stored and LZ segments. An LZ segment keeps its tokens, its side bytes (offsets and length extensions) and its literals in three streams.
- **Five kinds of token:** the two last offsets (rep0, rep1) and new offsets of 8, 16 and 24 bits.
- **Four parsers:** fast greedy (levels 1-3), lazy on two hash tables (4-8), optimal on 4-way buckets plus a long-match table (9-12), and a deeper optimal one (13-15). The optimal parsers also charge what a sequence costs to decode.
- **Frame mark.** FLG bit 1 and bit 29 of each block header, so older versions refuse the frame instead of misreading it. Blocks are independent and compress on `-T#` threads.

It decodes more than twice as fast as seq `-1` on the totals of Silesia and AIT, not on every file: x-ray and AIT A and G are below that at levels 4-15.

## LZ6S2: per-block codec dispatch

Every block records its codec (seq / light-LZ / raw escape) in the block header, so a frame can mix them. The encoder falls back to the fast LZ codec when seq gains less than 25%, and to raw for incompressible blocks.

## LZ6S3: content segmentation

The CLI reads 256KB windows and cuts a block when the window's order-0 entropy moves ≥ 1.0 bit/byte away from the open segment's profile (minimum segment 4MB). Each segment gets its own literal mode and transform. This recovers part of the per-file advantage inside a single mixed stream, such as a tar: Silesia.tar L15 29.46% → 28.34%.

## Multithreading (v1.6.10-pre)

Seq blocks are self-contained: no block refers to bytes of another, and a block's decoder needs nothing but its own payload. The CLI exploits that without touching the format (`-T#`, `programs/lz6mt.h`):

- **Compression (seq levels, --fast and, since v2.2.0, --hc).** The classic HC codec keeps table contents from the previous block, so which context compresses a block would change its bytes: `--hc1` and `-0` stay on one thread. The main thread reads, runs the LZ6S3 segmentation, updates the content checksum in input order, and hands each block to a small ordered worker pool. Each worker owns a frame context and compresses whole blocks (`LZ6F_compressBlockIndependent`); the main thread writes the finished blocks back **in input order**. The output is therefore byte-for-byte what one thread writes, whatever `-T` is.
- **Decompression.** The main thread splits the frame into blocks (4-byte header word + payload), workers decode them (`LZ6F_decompressBlockIndependent`, stateless), and the blocks are checksummed and written in order. The frame header is still validated by the ordinary frame decoder; frames with linked blocks (which this library no longer writes) fall back to the single-thread path.
- **Pool.** `2 x threads + 2` slots: blocks finish out of order but leave in order, so a slow early block holds its successors' slots and extra slots keep the workers fed. Workers are started on demand, so a small input does not spin up the whole pool. Slot buffers are sized to the block actually in flight.
- **Thread safety.** The lazily built code tables of the seq engine are filled by `LZ6_seq_init()`, which the frame context constructors call; after that the library has no mutable global state. Verified with ThreadSanitizer.

What bounds the speed-up: the number of blocks (one block is never split), the biggest block, and the main thread (reading, segmentation scan, `XXH32`, copy: about 270 MB/s). The default block size of seq levels on large inputs (B7, up to 256MB) makes few, large blocks; `-B5`/`-B4` make more of them at a small ratio cost. Measurements in [[Benchmarks]].

## Source map

| file | role |
|---|---|
| `lib/lz6.c` | fast LZ block encoder + LZ block decoder |
| `lib/lz6hc.c` | match finders (hash, row hash, chains, binary tree) and parsers (fast, lazy, price, optimal DP) |
| `lib/hc2/`, `lib/lz6hc2.h` | hc v2: decoder, parsers, public API |
| `lib/entropy/lz6rcopt.h` | the range coder of the adaptive blocks (levels 14-15) |
| `lib/lz6frame.c` | frame layer, per-block dispatch, checksums |
| `lib/entropy/lz6seq.c` | seq engine: sequence collection, literal modes, transforms, encoder + decoder |
| `lib/entropy/lz6fse.c` | rANS tables, order-0 and order-1 (context) coders |
| `lib/entropy/lz6huf.c` | canonical Huffman for literals |
| `lib/mem.h` | unaligned loads, match counting, wild copies |
| `programs/` | CLI (`lz6cli.c`, `lz6io.c`), test tools |
| `bakeoff/` | benchmark and safety harness (see [[Development]]) |
