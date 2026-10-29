# lz6

> **Level numbers.** The measurements on this page use the seq level numbers of v1.6.11-pre. v1.6.12-pre renumbered them: the old `-N` is `-(N-2)` now for N >= 3 (old `-3` = `-1`, old `-15` = `-13`) and the old `-2` and `-1` are `--fast=1` and `--fast=2` (a smaller, slower fast tier now: 30.45% and 32.56% on Silesia). See [[Getting-Started]].

**lz6** is a lossless compressor aiming at *maximum compression with fast decompression*. It is the successor of [LZ4](https://github.com/lz4/lz4) and [LZ5 v1.5](https://github.com/inikep/lz5): it started as a fork of LZ5 and grew into its own codec family, with an intentionally incompatible format.

Its competitors started as the fast-decoding compressors in the same space (zstd, lizard, misa77). Since 2026-10-18 the main yardstick is the **LZMA family and zpaq** (xz, lzma, fast-lzma2, uf-lzma2, zpaq 7.15, zpaqfranz, with RAR as a closed-source reference): lz6 aims at their ratio with a much faster decode. Both groups:

| codec | what it is | where lz6 stands |
|---|---|---|
| [zstd](https://github.com/facebook/zstd) | LZ77 + FSE/Huffman, the generalist | on one thread (Silesia, one session of 2026-10-09) lz6 decodes 1.1-1.4x faster than zstd at the same ratio from level 2 up (lz6 -3 28.79% vs zstd -6 28.89%: 1.23x; lz6 -15 25.12% vs zstd -19 24.96%: 1.40x) and encodes slower (0.57-0.86x, 3.8x at the top); zstd -1 still decodes 1.16x faster than lz6 -1 and zstd -3 is 0.37 points smaller than lz6 -2. lz6 also wins where its transforms apply (ooffice, x86 code: 4-5 points; x-ray, byte planes: 5-8 points), on AIT (mostly through one PRNG file) and in decode throughput with `-T` (see Benchmarks) |
| LZMA family: xz / lzma, [fast-lzma2](https://github.com/conor42/fast-lzma2), [uf-lzma2](https://github.com/YadeWira/ultra-fast-lzma2) | the ratio class lz6 is moving toward (v1.6.12-pre numbering, 2026-10-19) | lz6 -13 decodes **9-13x faster** on Silesia (1,118 MB/s against 88-124) and 19-27x on AIT, at a size about 2 points larger (24.98% against 22.88-23.02%); on AIT it is ahead of xz -9, lzma -9 and fast-lzma2 (45.36% against 45.92 / 46.00 / 45.50; uf-lzma2 -11 reaches 44.13%). The entry level `-1` (28.77%) is 4% bigger than `xz -1` (27.70%) at 3x the encode speed and 11-14x the decode speed. The gaps left: sao +15%, mozilla +15%, samba +12%, mr +12%, xml +10% against xz -9 |
| zpaq 7.15 / zpaqfranz, RAR 7.23 | zpaq: context mixing, symmetric and ~0.35 MB/s; RAR: closed source, LZ plus filters | zpaq -m5 is 19-26% smaller than everything else and ~3,000x slower to decode (Silesia 18.45%); RAR -m5 is level with lz6 -13 on Silesia (25.07% against 24.98%: it wins mr, x-ray, mozilla, ooffice, samba, xml, AIT H) and 3 points behind on AIT (48.62% against 45.36%) |
| [lizard](https://github.com/inikep/lizard) | LZ5 successor with entropy modes | lz6 -15 is 3.5 points smaller on Silesia (25.12% vs 28.62%); lizard -49 decodes 1.11x faster than lz6 -3 (28.62% vs 28.79%) but encodes at 1.9 MB/s |
| [misa77](https://github.com/welcome-to-the-sunny-side/misa77) | write-once/read-many LZ, memcpy-class decode | misa77 decodes ~4.6x faster (5.2 GB/s against 1.1 GB/s) at a ~17.5 points worse ratio (Silesia) |
| LZ4 / LZ5 | byte-wise LZ77, no entropy stage | what lz6 replaces: 5-19 points smaller than lz5 HC, 21-29 smaller than lz4 |

See [[Benchmarks]] for the measured numbers: the zstd, lizard, misa77 and lz4 rows are the 2026-10-09 session (v1.6.11-pre level numbers, see the note above), the LZMA/zpaq/RAR rows the 2026-10-19 session.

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

**Stable since v1.7.0.** The compressed formats (the frame format, the plain block format and the seq stream, [[Seq-Stream-Format]]) are frozen: a stream written by v1.6.11-pre or any later version decodes with every later version; streams written before v1.6.11-pre do not. What an encoder writes for the same input is not promised (levels are retuned between versions; 32-bit and 64-bit builds differ for some inputs; every stream decodes everywhere). Decoders are fuzz-tested (libFuzzer harnesses in `bakeoff/fuzz`, the mutation gate `bakeoff/seqgate.sh`, ASAN, UBSan, MSan, TSan); Windows binaries (win64 and win32) are VM-tested on Windows 7 SP1 and Windows 10.

## History

lz6 began as a fork of LZ5 v1.5. At one point the AI agent that was developing it was set to compete against the agent that was developing **ozip** (a compressor since discarded), to see which would win; lz6 won. As a trophy it took parts of ozip's entropy backend and built the **seq engine** (matches found by lz6's own match finder, coded as sequences with FSE/ANS, Huffman and rANS). The engine turned out so strong in ratio that it was hard to make fast, and lz6 was left half abandoned as a curiosity.

It was taken up again to compete with the fast compressors, but that fight went to a separate project, **syc**, which produced the algorithm **sylz** (v2, v3). So lz6 changed course: it stopped chasing the fast compressors and aims at the heavyweights, the LZMA family, zpaq and RAR, with a decoder that is far faster than theirs (see [[Benchmarks]]).

## License

MIT for lz6's own code, BSD-2 for the library files inherited from LZ4/LZ5, GPL v2 or later for the command line (also inherited). The table and the advice for embedding are in [[Development]]. CI runs on Linux x86-64 and arm64, macOS and under ASAN/UBSan, see the same page.

## Release history (v1.6.11-pre to v1.6.15-pre)

Moved here from the README. Newest first; the full list with measured costs is [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS), the comparisons are on [[Benchmarks]].

- v1.6.15-pre (see [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS)): **levels `-1` and `-8` are retuned**, the last two (encoder only: no format change and no decoder change; every other level writes the same bytes). Silesia: `-1` 28.77% -> 28.33%, `-8` 25.55% -> 25.42%, with the decode cycles within +-0.3% and the encode 12% and 17% dearer. The [[Benchmarks]] section starts with the comparison.
- v1.6.14-pre (see [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS)): **levels `-9` to `-13` are retuned** (encoder only: no format change and no decoder change; the fast tier and `-1` to `-8` write the same bytes). Silesia: `-9` 25.33% -> 25.19%, `-10` 25.09% -> 25.00%, `-11` 25.01% -> 24.92%, `-12` 24.99% -> 24.90%, `-13` 24.98% -> 24.87%, with the decode cycles 0.1-0.8% lower and the encode 8-22% dearer. The [[Benchmarks]] section starts with the comparison.
- v1.6.13-pre (see [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS)): **levels `-2` to `-7` are retuned** (encoder only: no format change and no decoder change, every stream decodes with v1.6.12-pre; the fast tier, `-1` and `-8` to `-13` write the same bytes). Silesia: `-2` 28.09% -> 27.65%, `-3` 27.45% -> 27.35%, `-4` 27.32% -> 27.23%, `-5` 27.21% -> 26.98%, `-6` 26.90% -> 26.44%, `-7` 26.60% -> 26.08%, with the decode cycles 0.4-1.5% lower at every one of them and the encode 1-24% dearer. The [[Benchmarks]] section starts with the comparison.
- v1.6.12-pre (see [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS)): **the seq level numbers move** (`-1`..`-13`, plus a `--fast[=N]` tier: v1.6.11-pre's `-N` is `-(N-2)` for N >= 3, same bytes), a polished fast tier (Silesia 33.09% -> 32.56% and 31.58% -> 30.45%), a **level guard** that stops levels 3-15 from losing to level 1 on small-alphabet data (AIT A -4%, 2x faster to decode), and **byte-delta plane lanes** (`mr` -5.7%, `x-ray` -2.2% at level 13, both decode faster; a seq format extension: streams that use them need v1.6.12-pre, every older stream still decodes). Silesia level 13: 25.12% -> 24.98%. The [[Benchmarks]] section starts with the v1.6.12-pre against v1.6.11-pre comparison.
- v1.6.11-pre: a rewritten seq decoder that decodes 1.3-1.7x faster with the same compressed bytes, tighter length-code widths (-0.2..-0.3% bytes, a seq format change: streams written by v1.6.10-pre and earlier do not decode) and two memory-safety fixes for corrupt input.
- v1.7.0, the first stable release: the formats are frozen (a stream written by v1.6.11-pre or later decodes with every later version; the seq stream is now specified in [[Seq-Stream-Format]]) and a test campaign before it found and fixed four bugs that the `-pre` series had. **Compressor:** a block with a run of more than 16 MiB of literals or a match, or more than 2^24 sequences, gave a stream that did not decode, and `lz6 -1 file` was enough to hit it on a file larger than 16 MiB (40 MB of zeros, compressed ISOs and disk images); the compressed bytes at the chain and tree levels and with `--hc` depended on the address of the source buffer (a second, equally valid stream in about 1% of the runs of the static Linux binary, every run without ASLR). **Decoder:** the plain block decoder read one byte past a 1-byte input. **Command line:** an unanswered overwrite prompt (stdin closed) overwrote the file, a failed read was taken for the end of the file (hang, or a shorter frame reported as success), `-t` accepted any file, `-B8` meant `-8`. Plus the library's `make install` (the `.a` held source files, the `.so` was not linked with libm, the pkg-config file named lz4). For ordinary inputs the compressed bytes are the same as v1.6.15-pre's, and the decode costs 0.5-3.2% fewer cycles than v1.6.11-pre's at the seven levels measured (see [NEWS](https://github.com/YadeWira/lz6/blob/master/NEWS)).
