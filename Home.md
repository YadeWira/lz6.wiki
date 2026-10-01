# lz6

**lz6** is an experimental lossless compressor aiming at *maximum compression with fast decompression*. It is the successor of [LZ4](https://github.com/lz4/lz4) and [LZ5 v1.5](https://github.com/inikep/lz5): it started as a fork of LZ5 and grew into its own codec family, with an intentionally incompatible format.

Its competitors are the fast-decoding compressors in the same space:

| codec | what it is | where lz6 stands |
|---|---|---|
| [zstd](https://github.com/facebook/zstd) | LZ77 + FSE/Huffman, the generalist | zstd -19 wins Silesia by 0.24 points and decodes 1.13x faster (lz6 wins ooffice, the x86 DLL, by 4 points); on AIT lz6 wins, mostly through one PRNG file (see Benchmarks) |
| [lizard](https://github.com/inikep/lizard) | LZ5 successor with entropy modes | lz6 is 2.9 points smaller on Silesia; lizard decodes 2.2x faster |
| [misa77](https://github.com/welcome-to-the-sunny-side/misa77) | write-once/read-many LZ, memcpy-class decode | misa77 decodes ~10x faster at a ~17 points worse ratio (Silesia) |
| LZ4 / LZ5 | byte-wise LZ77, no entropy stage | what lz6 replaces: 5-19 points smaller than lz5 HC, 21-29 smaller than lz4 |

See [[Benchmarks]] for the measured numbers.

## Pages

- [[Getting Started]]: build, CLI, levels
- [[Architecture]]: the two engines, per-block dispatch (LZ6S2), content segmentation (LZ6S3), transforms
- [[Seq Stream Format]]: byte-level layout of a seq block
- [[Decoder Internals]]: how the seq decoder is organised and why
- [[Portable Profile]]: the frozen byte-aligned HC format, decodable by any zpaq through a ZPAQL post-processor
- [[Benchmarks]]: lz6 against zstd, lizard, misa77, lz4, lz5
- [[Development]]: the `bakeoff/` harness, safety gates, corpora, workflow rules
- [[Roadmap]]: open directions, including format-level options for decode speed

## Status

Experimental: the seq block format changes between `-pre` versions without a compatibility shim (see `NEWS`). The frame HC levels (`--hc`) are stable. Decoders are fuzz-tested (corrupt raw streams and corrupt frames through the full `LZ6F_decompress` path, ASAN + UBSan, exact-size output buffers); Windows binaries are VM-tested on Windows 7 SP1 x64 and Windows 10.
