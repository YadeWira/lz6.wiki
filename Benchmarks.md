# Benchmarks

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

lz6 numbers are the seq engine with the v1.6.4-pre decoder (2026-09-22). The machine is shared, so treat decode speeds as ±5%.

## Silesia

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| zstd 1.5.7 -19 | 52,891,946 | 24.95% | 2.4 | 773 |
| **lz6 -15** | **55,929,013** | **26.39%** | 2.0 | **373** |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.7 | 1,141 |
| **lz6 -9** | **61,487,881** | **29.01%** | 16.0 | **345** |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 1.9 | 740 |
| **lz6 -2** | **67,645,372** | **31.92%** | 37.0 | **364** |
| **lz6 -1** | **70,883,628** | **33.44%** | 39.6 | **354** |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 342 | 1,121 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 310 | 1,179 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 48 | 4,965 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 513 | 3,455 |

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,195,697** | **46.66%** | 1.7 | **300** |
| **lz6 -9** | **5,241,048** | **47.06%** | 17.4 | **312** |
| **lz6 -2** | **5,433,041** | **48.79%** | 73.7 | **362** |
| **lz6 -1** | **5,561,279** | **49.94%** | 81.8 | **368** |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 4.9 | 1,093 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 439 | 1,377 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.1 | 1,551 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 1.9 | 990 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 443 | 1,882 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 51 | 7,787 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 787 | 5,153 |

## Reading

- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 4.6 points (Silesia) and 18.8 points (AIT) smaller than lz5 HC -15, and 21-29 points smaller than lz4. lz5 HC -15 decodes 2-3x faster than the seq engine; for that speed class use `--hc`.
- **Against zstd.** lz6 wins AIT by 9 points. On Silesia lz6 -15 is 1.4 points behind zstd -19 and decodes ~2x slower. The remaining Silesia losses concentrate in mozilla, sao and ooffice, where literals do not compress for a byte-context model.
- **Against lizard.** lz6 -15 is 2.2 points smaller on Silesia (15 on AIT). lizard -49 decodes ~3x faster.
- **Against misa77.** It is a different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and 16-27 points worse ratio than lz6 -15.

## Decoder progress

Same harness, same machine. lz6 decode MB/s before and after the v1.6.4-pre decoder:

| | before | after |
|---|---:|---:|
| Silesia -15 | 274 | 373 (+36%) |
| Silesia -9 | 239 | 345 (+45%) |
| Silesia -2 | 255 | 364 (+43%) |
| AIT -15 | 234 | 300 (+29%) |
| AIT -2 | 278 | 362 (+30%) |

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]]. Full level sweeps (all lz6 levels, brotli, xz, zlib) are in `bakeoff/VS_CODECS.md`; its lz6 rows predate this decoder.
