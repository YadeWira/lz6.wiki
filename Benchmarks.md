# Benchmarks

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

Full sweep of 2026-09-22 on master `8c1713c` (the v1.6.4-pre decoder); all levels and brotli/xz/zlib are in `bakeoff/VS_CODECS.md`. The machine is shared, so treat decode speeds as ±5%.

## Silesia

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| uf-lzma2 1.1.0 -10 (asm decoder) | 48,673,262 | 22.96% | 3.3 | 111 |
| fastlzma2 1.0.1 -10 (C decoder) | 48,673,262 | 22.96% | 3.3 | 81 |
| zstd 1.5.7 -19 | 52,891,946 | 24.95% | 2.7 | 790 |
| **lz6 -15** | **55,929,013** | **26.39%** | 2.2 | **399** |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.9 | 1,198 |
| **lz6 -9** | **61,487,881** | **29.01%** | 16.8 | **356** |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 2.1 | 750 |
| **lz6 -2** | **67,645,372** | **31.92%** | 38.4 | **363** |
| **lz6 -1** | **70,883,628** | **33.44%** | 41.3 | **372** |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 358 | 1,205 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 323 | 1,227 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 51.1 | 5,154 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 541 | 3,580 |
| memlz 0.2 beta | 126,970,186 | 59.91% | 963 | 888 |

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,195,697** | **46.66%** | 1.7 | **291** |
| **lz6 -9** | **5,241,048** | **47.06%** | 16.9 | **311** |
| **lz6 -2** | **5,433,041** | **48.79%** | 79.3 | **359** |
| **lz6 -1** | **5,561,279** | **49.94%** | 87.4 | **373** |
| uf-lzma2 1.1.0 -10 (asm decoder) | 7,067,576 | 53.80% | 6.2 | 64 |
| fastlzma2 1.0.1 -10 (C decoder) | 7,067,576 | 53.80% | 6.2 | 47 |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 4.7 | 1,053 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 432 | 1,342 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.1 | 1,553 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 2.0 | 920 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 430 | 1,909 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 48.9 | 7,762 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 689 | 4,638 |
| memlz 0.2 beta | 10,724,346 | 81.64% | 1,873 | 1,713 |

## Reading

- **Against LZMA2 (uf-lzma2, fastlzma2).** uf-lzma2 -10 has the best Silesia ratio in the table (22.96%), 3.4 points under lz6 -15, but it decodes at ~110 MB/s: lz6 -15 decodes 3.6x faster. On AIT lz6 -15 is 7.1 points smaller. uf-lzma2 and fastlzma2 produce byte-identical streams; the uf-lzma2 row uses Igor Pavlov's assembler LZMA decoder (+36-48% decode over the C decoder in lzbench's fastlzma2 build).
- **memlz** is a compression-speed codec (~0.9 GB/s both ways on Silesia) with a worse ratio than lz4; it marks the fast end of the field.

- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 4.6 points (Silesia) and 18.8 points (AIT) smaller than lz5 HC -15, and 21-29 points smaller than lz4. lz5 HC -15 decodes ~2-3x faster than the seq engine; for that speed class use `--hc`.
- **Against zstd.** lz6 wins AIT by 9 points. On Silesia lz6 -15 is 1.4 points behind zstd -19 and decodes ~2x slower. lz6 -15 now decodes faster than brotli -11 (399 vs 359 MB/s), which is 2.6 points smaller. The remaining Silesia losses concentrate in mozilla, sao and ooffice, where literals do not compress for a byte-context model.
- **Against lizard.** lz6 -15 is 2.2 points smaller on Silesia (15 on AIT). lizard -49 decodes ~3x faster.
- **Against misa77.** It is a different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and 16-27 points worse ratio than lz6 -15.

## Decoder progress

Same harness, same machine. lz6 decode MB/s before and after the v1.6.4-pre decoder:

| | before | after |
|---|---:|---:|
| Silesia -15 | 274 | 399 (+46%) |
| Silesia -9 | 239 | 356 (+49%) |
| Silesia -2 | 255 | 363 (+42%) |
| Silesia -1 | 260 | 372 (+43%) |
| AIT -15 | 234 | 291 (+25%) |
| AIT -2 | 278 | 359 (+29%) |

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]].
