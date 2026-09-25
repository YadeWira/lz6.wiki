# Roadmap

State at v1.6.6-pre. Silesia L15: 25.43% at ~557 MB/s decode; zstd -19: 24.96% at ~789 MB/s.

## Done

- **Seq v2 (v1.6.4-pre):** tANS for ll/ml/of in one backward bitstream, one refill per sequence, bulk literal decode, prefetch 16 sequences ahead.
- **Entropy-priced optimal parser and a monotonic level ladder (v1.6.5-pre).**
- **Offset low bits in the entropy coder (v1.6.6-pre):** -1.1% on Silesia, mostly binary files.
- **Fast-level encode (v1.6.6-pre):** L1-3 ~2.5x faster.

## Decode speed: the structural gap

The seq decoder is instruction-bound (IPC ~2.5, ~310 instructions per sequence including literals and copies). Two interleaved sequence bitstreams were tried and measured 6.5% slower. Gains now mean fewer instructions per sequence:

| idea | what changes | expected effect | ratio risk |
|---|---|---|---|
| **Leaner stage A** | fewer table loads / branches per sequence (pack ll/ml extra-bit counts into the tANS entries, one combined state update) | stage A is ~65% of decode time | none (decoder only) |
| **4-stream Huffman literals** | literal stream split in 4 (zstd HUF 4X) | literal phase faster on Huffman blocks | ~6-byte jump table per block |
| **Fused single pass** | decode sequences inline instead of materialising symbol arrays | less memory traffic on large blocks | none |

Each needs the usual gates (round-trip, ASAN/UBSan exact-size fuzz, ratio on AIT and Silesia) and a `NEWS` entry if it breaks the format.

## Ratio

- **The remaining Silesia losses to zstd -19** are binary or structured files: sao (69.75 vs 68.95%), ooffice (44.39 vs 42.18%), mr (33.25 vs 31.16%), mozilla (30.18 vs 29.41%), samba (19.51 vs 18.04%).
- **Candidates:** a literal model guided by the match byte (LZMA-style "matched literals" as a new coder, not a mode); a separate 4-bit align state for offsets (measured offline as close to the joint 3-bit symbol, so a small gain at best).
- **Refuted** (see `bakeoff/COMPETITORS.md` and NEWS): order-1 gate changes, window caps, entropy prices in the L4-10 heuristic parsers, bucket "slots" for offsets.
- **Single block vs per file:** LZ6S3 segmentation recovers only part of the ~5% gap on Silesia.tar.

## Encode speed

At L2 the match finder is ~63% of the time and memory-bound (hash and window misses). Further speed means changing the parse (skip heuristics, hash of fewer positions), which trades ratio.
