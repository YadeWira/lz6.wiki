# Roadmap

## Decode speed: the structural gap

After the decoder rewrite and seq v2, lz6 seq decodes 440-495 MB/s on Silesia (~7.7 cycles/byte). zstd -19 decodes ~780 MB/s and lizard -49 ~1160 MB/s. Seq v2 already did the first row below (tANS, one bitstream); two interleaved sequence bitstreams were tried and measured 6.5% slower (the decoder is instruction-bound). Remaining ideas:

| idea | what changes | expected effect | ratio risk |
|---|---|---|---|
| **tANS (table FSE) for ll/ml/of** | zstd-style state machine: `state = table[state].next + bits`, no multiply per symbol | symbol phase ~2x faster | none (same model) |
| **2 interleaved states per stream** | encoder emits two rANS states per stream | breaks the per-symbol dependency chain | ~8 bytes per stream |
| **4-stream Huffman literals** | literal stream split in 4 (zstd HUF 4X) | literal phase ~2-3x on Huffman blocks | ~6-byte jump table per block |
| **Offset residual layout** | the 25 per-bucket top-8 streams become one stream (or zstd-style raw bits) | removes the per-bucket cursor and 25 table builds | must be measured: the top-8 model is part of the ratio |
| **Fused single pass** | decode sequences inline instead of materialising symbol arrays | less memory traffic, fewer page faults on large blocks | none |

Each of these needs the usual gates (round-trip, ASAN/UBSan exact-size fuzz, ratio on AIT and Silesia) and a `NEWS` entry for the format break.

## Ratio

- **mozilla / sao / ooffice** are the remaining large Silesia losses to zstd -19, and all three are binary or structured files. H1 (order-1 gate), H2 (window cap) and H3 (matched literals) are refuted, see `bakeoff/COMPETITORS.md`. The next candidate is a bit-wise literal model guided by the match byte (LZMA-style), which is a new literal coder rather than a mode.
- **Single block vs per file.** LZ6S3 segmentation recovers only part of the ~5% gap on Silesia.tar.

## Levels

L4 = L5 and L6 = L7 on AIT, and L11-L15 lie within 0.03 points while encode speed varies 4x. The level ladder can be tightened.
