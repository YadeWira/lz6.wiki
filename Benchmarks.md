# Benchmarks

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

Full sweep of 2026-09-25, v1.6.6-pre; the fastlzma2/uf-lzma2/memlz rows are from the 2026-09-22/23 runs on the same machine (uf-lzma2 1.3/1.4 give the same bytes on this path, per its author). The machine is shared, so treat decode speeds as ±5%.

## Silesia

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| uf-lzma2 1.2.0 -11 (asm decoder) | None48,483,163None | 22.88% | 1.2 | 118 |
| fastlzma2 1.0.1 -10 (C decoder) | None48,673,262None | 22.97% | 3.3 | 81.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | None48,673,262None | 22.97% | 3.3 | 110 |
| zstd 1.5.7 -19 | None52,891,946None | 24.96% | 2.8 | 789 |
| **lz6 -15** | **53,902,064** | **25.43%** | 0.7 | **557** |
| **lz6 -13** | **54,033,023** | **25.50%** | 1.4 | **566** |
| **lz6 -12** | **54,362,516** | **25.65%** | 2.8 | **569** |
| **lz6 -10** | **55,320,016** | **26.10%** | 4.4 | **563** |
| **lz6 -8** | **58,052,310** | **27.39%** | 8.3 | **524** |
| **lz6 -7** | **59,710,849** | **28.17%** | 16.2 | **491** |
| lizard 2.1 -49 | None60,667,327None | 28.62% | 1.9 | 1,200 |
| **lz6 -4** | **63,630,196** | **30.02%** | 27.3 | **437** |
| lz5 v1.5 HC -15 | None65,595,195None | 30.95% | 2.1 | 741 |
| **lz6 -2** | **67,504,846** | **31.85%** | 95.8 | **464** |
| **lz6 -1** | **70,837,510** | **33.42%** | 106 | **457** |
| zstd 1.5.7 -1 | None73,229,468None | 34.55% | 354 | 1,205 |
| lizard 2.1 -30 | None85,765,250None | 40.47% | 328 | 1,243 |
| misa77 0.6.0 -1 | None90,385,225None | 42.65% | 51.1 | 5,149 |
| lz4 1.10.0 | None100,880,147None | 47.60% | 543 | 3,617 |
| memlz 0.2 beta | None126,970,186None | 59.91% | 963 | 888 |

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,094,075** | **38.78%** | 1.7 | **432** |
| **lz6 -13** | **5,097,074** | **38.80%** | 3.4 | **435** |
| **lz6 -8** | **5,150,050** | **39.20%** | 12.4 | **433** |
| **lz6 -2** | **5,439,439** | **41.41%** | 141 | **435** |
| **lz6 -1** | **5,569,779** | **42.40%** | 166 | **444** |
| uf-lzma2 1.2.0 -11 (asm decoder) | None6,914,570None | 52.64% | 2.2 | 64.8 |
| fastlzma2 1.0.1 -10 (C decoder) | None7,067,576None | 53.80% | 6.2 | 47.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | None7,067,576None | 53.80% | 6.2 | 63.9 |
| zstd 1.5.7 -19 | None7,351,946None | 55.97% | 5.5 | 1,089 |
| zstd 1.5.7 -1 | None7,869,981None | 59.91% | 440 | 1,381 |
| lizard 2.1 -49 | None8,041,060None | 61.21% | 5.5 | 1,553 |
| lz5 v1.5 HC -15 | None8,603,507None | 65.49% | 2.1 | 994 |
| lizard 2.1 -30 | None8,756,123None | 66.66% | 456 | 1,934 |
| misa77 0.6.0 -1 | None9,628,088None | 73.29% | 50.9 | 7,789 |
| lz4 1.10.0 | None9,938,605None | 75.66% | 791 | 5,088 |
| memlz 0.2 beta | None10,724,346None | 81.64% | 1,872 | 1,713 |

**Read AIT with care: one file decides it.** D is glibc `random()` output; lz6 regenerates it from its seed (2,000,000 → 7 bytes) and every other codec stores it raw. Without D:

| codec | without D | A | B | C | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **lz6 -15** | 45.74% | 54.75% | 18.44% | 27.04% | 79.53% | 79.39% | 29.32% | 40.12% |
| brotli -11 | 45.27% | 50.85% | 17.41% | 24.92% | 84.75% | 79.28% | 30.97% | 36.26% |
| uf-lzma2 -10 | 45.50% | 51.87% | 17.78% | 24.78% | 85.52% | 82.53% | 28.53% | 35.97% |
| xz -9 | 45.92% | 53.34% | 17.76% | 24.72% | 85.84% | 82.38% | 29.71% | 35.87% |
| zstd -19 | 48.06% | 51.77% | 18.06% | 26.66% | 88.52% | 87.83% | 31.61% | 38.49% |
| uf-lzma2 -11 | 44.13% | 51.87% | 17.78% | 24.59% | 78.01% | 79.12% | 28.51% | 35.86% |

lz6 has the best E among the codecs without a per-file parameter search (uf-lzma2 -11's lc/lp/pb search takes it: 78.01%); on F brotli -11 and uf-lzma2 -11 are slightly smaller (within 0.3 points); on A, B, C and H it still trails zstd -19, by 3.0/0.4/0.4/1.6 points (6.0/1.2/2.2/2.5 before the entropy-priced parser). Without D lz6 -15 (45.74%) is now ahead of xz -9 and zstd -19. Until 2026-09-22 these pages compared lz6's 7-file ratio (then 46.66%) with the other codecs' 8-file totals: a parser bug dropped D from lz6's denominator only (reported by uf-lzma2, fixed in `bakeoff/parse_lzbench.py`).

## Reading

- **Against LZMA2 (uf-lzma2, fastlzma2).** uf-lzma2 -11 has the best Silesia ratio in the table (22.88%), 2.6 points under lz6 -15, at ~110-118 MB/s decode; lz6 -15 decodes ~4.7x faster. uf-lzma2 and fastlzma2 produce byte-identical streams at levels 1-10; the uf-lzma2 rows use Igor Pavlov's assembler LZMA decoder (+36-48% decode over the C decoder in lzbench's fastlzma2 build).
- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 5.5 points smaller than lz5 HC -15 on Silesia and 22 points smaller than lz4.
- **Against zstd.** On Silesia lz6 -15 is 0.47 points behind zstd -19 (1.56 before v1.6.5-pre, 0.76 before v1.6.6-pre) and decodes 1.42x slower. It wins webster and x-ray per file and ties osdb; the remaining losses are binary/structured files (sao, ooffice, mr, mozilla, samba), narrower since the offset low-bits model.
- **Against brotli.** lz6 -15 decodes 1.5x faster than brotli -11, which is 1.7 points smaller.
- **Against lizard.** lz6 -15 is 3.2 points smaller on Silesia; lizard -49 decodes 2.2x faster.
- **Against misa77.** A different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and ~17 points worse ratio than lz6 -15 on Silesia.
- **memlz** is a compression-speed codec (~0.9 GB/s both ways on Silesia) with a worse ratio than lz4; it marks the fast end of the field.

## Progress

Same harness, same machine. lz6 seq on Silesia:

| | v1.6.3-pre | v1.6.4-pre (decoder rewrite + seq v2) | v1.6.5-pre (priced parser, ladder, BMI2) | v1.6.6-pre (offset low bits, fast encode) |
|---|---:|---:|---:|---:|
| level 15, ratio | 26.39% | 26.52% | 25.72% | **25.43%** |
| level 15, decode | 274 MB/s | 493 MB/s | 540 MB/s | **557 MB/s** |
| level 2, ratio | | 32.00% | 32.00% | **31.85%** |
| level 2, encode | | | 39.3 MB/s | **95.8 MB/s** |
| level 2, decode | 255 MB/s | 446 MB/s | 469 MB/s | **464 MB/s** |

AIT is left out of this table: its v1.6.3-pre numbers were measured without file D (the parser bug above), so they are not comparable.

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]].
