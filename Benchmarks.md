# Benchmarks

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

Full sweep of 2026-09-25, v1.6.7-pre; the fastlzma2/uf-lzma2/memlz rows are from the 2026-09-22/23 runs on the same machine (uf-lzma2 1.3/1.4 give the same bytes on this path, per its author). The machine is shared, so treat decode speeds as ±5%.

## Silesia

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| uf-lzma2 1.2.0 -11 (asm decoder) | 48,483,163 | 22.88% | 1.2 | 118 |
| fastlzma2 1.0.1 -10 (C decoder) | 48,673,262 | 22.97% | 3.3 | 81.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 48,673,262 | 22.97% | 3.3 | 110 |
| zstd 1.5.7 -19 | 52,891,946 | 24.96% | 2.8 | 784 |
| **lz6 -15** | **53,929,126** | **25.45%** | 0.7 | **601** |
| **lz6 -13** | **53,992,880** | **25.48%** | 1.4 | **615** |
| **lz6 -12** | **54,151,986** | **25.55%** | 2.8 | **617** |
| **lz6 -10** | **55,107,589** | **26.00%** | 4.3 | **610** |
| **lz6 -8** | **57,874,091** | **27.31%** | 8.1 | **562** |
| **lz6 -7** | **58,543,789** | **27.62%** | 16.2 | **542** |
| **lz6 -5** | **59,460,886** | **28.06%** | 36.2 | **577** |
| **lz6 -4** | **60,412,245** | **28.50%** | 45.8 | **560** |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.9 | 1,190 |
| **lz6 -3** | **61,766,808** | **29.14%** | 61.1 | **539** |
| zstd 1.5.7 -5 | 62,751,501 | 29.61% | 101 | 809 |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 2.1 | 765 |
| **lz6 -2** | **67,528,503** | **31.86%** | 96.6 | **496** |
| **lz6 -1** | **70,858,255** | **33.43%** | 107 | **485** |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 351 | 1,203 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 323 | 1,220 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 51.3 | 5,157 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 546 | 3,639 |
| memlz 0.2 beta | 126,970,186 | 59.91% | 963 | 888 |

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,100,395** | **38.83%** | 1.6 | **436** |
| **lz6 -13** | **5,104,969** | **38.86%** | 3.2 | **435** |
| **lz6 -8** | **5,155,127** | **39.24%** | 12.0 | **429** |
| **lz6 -3** | **5,241,400** | **39.90%** | 96.8 | **438** |
| **lz6 -2** | **5,439,718** | **41.41%** | 140 | **441** |
| **lz6 -1** | **5,569,986** | **42.40%** | 164 | **449** |
| uf-lzma2 1.2.0 -11 (asm decoder) | 6,914,570 | 52.64% | 2.2 | 64.8 |
| fastlzma2 1.0.1 -10 (C decoder) | 7,067,576 | 53.80% | 6.2 | 47.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 7,067,576 | 53.80% | 6.2 | 63.9 |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 5.2 | 1,070 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 436 | 1,378 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.5 | 1,555 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 2.1 | 974 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 451 | 1,927 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 50.3 | 7,798 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 782 | 5,086 |
| memlz 0.2 beta | 10,724,346 | 81.64% | 1,872 | 1,713 |

**Read AIT with care: one file decides it.** D is glibc `random()` output; lz6 regenerates it from its seed (2,000,000 → 7 bytes) and every other codec stores it raw. Without D:

| codec | without D | A | B | C | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **lz6 -15** | 45.80% | 55.27% | 18.44% | 27.05% | 79.45% | 79.39% | 29.32% | 40.14% |
| brotli -11 | 45.27% | 50.85% | 17.41% | 24.92% | 84.75% | 79.28% | 30.97% | 36.26% |
| uf-lzma2 -10 | 45.50% | 51.87% | 17.78% | 24.78% | 85.52% | 82.53% | 28.53% | 35.97% |
| xz -9 | 45.92% | 53.34% | 17.76% | 24.72% | 85.84% | 82.38% | 29.71% | 35.87% |
| zstd -19 | 48.06% | 51.77% | 18.06% | 26.66% | 88.52% | 87.83% | 31.61% | 38.49% |
| uf-lzma2 -11 | 44.13% | 51.87% | 17.78% | 24.59% | 78.01% | 79.12% | 28.51% | 35.86% |

lz6 has the best E among the codecs without a per-file parameter search (uf-lzma2 -11's lc/lp/pb search takes it: 78.01%); on F brotli -11 and uf-lzma2 -11 are slightly smaller (within 0.3 points); on A, B, C and H it still trails zstd -19, by 3.5/0.4/0.4/1.7 points (6.0/1.2/2.2/2.5 before the entropy-priced parser). Without D lz6 -15 (45.80%) is ahead of xz -9 and zstd -19. Until 2026-09-22 these pages compared lz6's 7-file ratio (then 46.66%) with the other codecs' 8-file totals: a parser bug dropped D from lz6's denominator only (reported by uf-lzma2, fixed in `bakeoff/parse_lzbench.py`).

## Reading

- **Against LZMA2 (uf-lzma2, fastlzma2).** uf-lzma2 -11 has the best Silesia ratio in the table (22.88%), 2.6 points under lz6 -15, at ~110-118 MB/s decode; lz6 -15 decodes ~5x faster. uf-lzma2 and fastlzma2 produce byte-identical streams at levels 1-10; the uf-lzma2 rows use Igor Pavlov's assembler LZMA decoder (+36-48% decode over the C decoder in lzbench's fastlzma2 build).
- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 5.5 points smaller than lz5 HC -15 on Silesia and 22 points smaller than lz4.
- **Against zstd.** On Silesia lz6 -15 is 0.49 points behind zstd -19 (1.56 before v1.6.5-pre, 0.76 before v1.6.6-pre) and decodes 1.30x slower. At the fast end, lz6 -3 is smaller than zstd -5 (29.14% vs 29.61%) but zstd -5 encodes 1.7x and decodes 1.5x faster. It wins webster and x-ray per file and ties osdb; the remaining losses are binary/structured files (sao, ooffice, mr, mozilla, samba), narrower since the offset low-bits model.
- **Against brotli.** lz6 -15 decodes 1.5x faster than brotli -11, which is 1.7 points smaller.
- **Against lizard.** lz6 -15 is 3.2 points smaller on Silesia; lizard -49 decodes 2.0x faster.
- **Against misa77.** A different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and ~17 points worse ratio than lz6 -15 on Silesia.
- **memlz** is a compression-speed codec (~0.9 GB/s both ways on Silesia) with a worse ratio than lz4; it marks the fast end of the field.

## Progress

Same harness, same machine. lz6 seq on Silesia:

| | v1.6.3-pre | v1.6.4-pre (decoder rewrite + seq v2) | v1.6.5-pre (priced parser, ladder, BMI2) | v1.6.6-pre (offset low bits, fast encode) | v1.6.7-pre (row hash, rich decode entries) |
|---|---:|---:|---:|---:|---:|
| level 15, ratio | 26.39% | 26.52% | 25.72% | 25.43% | **25.45%** |
| level 15, decode | 274 MB/s | 493 MB/s | 540 MB/s | 557 MB/s | **601 MB/s** |
| level 2, ratio | | 32.00% | 32.00% | 31.85% | **31.86%** |
| level 2, encode | | | 39.3 MB/s | 95.8 MB/s | **96.6 MB/s** |
| level 2, decode | 255 MB/s | 446 MB/s | 469 MB/s | 464 MB/s | **496 MB/s** |
| level 3, ratio | | | 32.00% | 31.73% | **29.14%** |

AIT is left out of this table: its v1.6.3-pre numbers were measured without file D (the parser bug above), so they are not comparable.

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]].
