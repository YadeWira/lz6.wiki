# Benchmarks

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

Full sweep of 2026-09-23 on master `721fa64` (seq v2); the fastlzma2/uf-lzma2/memlz rows are from the 2026-09-22 run on the same machine; all levels and brotli/xz/zlib are in `bakeoff/VS_CODECS.md`. The machine is shared, so treat decode speeds as ±5%.

## Silesia

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| uf-lzma2 1.1.0 -11 (asm decoder) | 48,483,163 | 22.88% | 1.2 | 118 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 48,673,262 | 22.97% | 3.3 | 110 |
| fastlzma2 1.0.1 -10 (C decoder) | 48,673,262 | 22.97% | 3.3 | 81 |
| zstd 1.5.7 -19 | 52,891,946 | 24.96% | 2.7 | 778 |
| **lz6 -15** | **56,210,308** | **26.52%** | 2.2 | **493** |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.8 | 1,158 |
| **lz6 -9** | **61,914,243** | **29.21%** | 17.2 | **451** |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 2.1 | 739 |
| **lz6 -2** | **67,826,536** | **32.00%** | 39.3 | **446** |
| **lz6 -1** | **71,030,356** | **33.51%** | 41.0 | **438** |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 348 | 1,173 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 323 | 1,220 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 50.6 | 5,190 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 543 | 3,546 |
| memlz 0.2 beta | 126,970,186 | 59.91% | 963 | 888 |

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,193,670** | **39.54%** | 2.1 | **405** |
| **lz6 -9** | **5,238,723** | **39.88%** | 21.0 | **410** |
| **lz6 -2** | **5,429,532** | **41.33%** | 94.5 | **436** |
| **lz6 -1** | **5,557,735** | **42.31%** | 106 | **446** |
| uf-lzma2 1.1.0 -11 (asm decoder) | 6,914,570 | 52.64% | 2.2 | 65 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 7,067,576 | 53.80% | 6.2 | 64 |
| fastlzma2 1.0.1 -10 (C decoder) | 7,067,576 | 53.80% | 6.2 | 47 |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 5.3 | 1,085 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 431 | 1,360 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.3 | 1,537 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 2.1 | 985 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 456 | 1,919 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 50.8 | 7,826 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 786 | 5,119 |
| memlz 0.2 beta | 10,724,346 | 81.64% | 1,872 | 1,713 |

**Read AIT with care: one file decides it.** D is glibc `random()` output; lz6 regenerates it from its seed (2,000,000 → 7 bytes) and every other codec stores it raw. Without D:

| codec | without D | A | B | C | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **lz6 -15** | 46.64% | 57.77% | 19.27% | 28.90% | 79.76% | 79.43% | 29.35% | 41.02% |
| brotli -11 | 45.27% | 50.85% | 17.41% | 24.92% | 84.75% | 79.28% | 30.97% | 36.26% |
| uf-lzma2 -10 | 45.50% | 51.87% | 17.78% | 24.78% | 85.52% | 82.53% | 28.53% | 35.97% |
| xz -9 | 45.92% | 53.34% | 17.76% | 24.72% | 85.84% | 82.38% | 29.71% | 35.87% |
| zstd -19 | 48.06% | 51.77% | 18.06% | 26.66% | 88.52% | 87.83% | 31.61% | 38.49% |
| uf-lzma2 -11 | 44.13% | 51.87% | 17.78% | 24.59% | 78.01% | 79.12% | 28.51% | 35.86% |

lz6 has the best E among the codecs without a per-file parameter search (uf-lzma2 -11's lc/lp/pb search takes it: 78.01%); on F brotli -11 and uf-lzma2 -11 are slightly smaller (within 0.3 points); it is close on G; on A, B, C and H it loses even to zstd -19. Until 2026-09-22 these pages compared lz6's 7-file ratio (then 46.66%) with the other codecs' 8-file totals: a parser bug dropped D from lz6's denominator only (reported by uf-lzma2, fixed in `bakeoff/parse_lzbench.py`).

## Reading

- **Against LZMA2 (uf-lzma2, fastlzma2).** uf-lzma2 -11 has the best Silesia ratio in the table (22.88%; -10: 22.97%), 3.6 points under lz6 -15, but it decodes at ~110-118 MB/s: lz6 -15 decodes ~4.2x faster. On AIT without D, uf-lzma2 -10 is 1.1 points smaller than lz6 -15. uf-lzma2 and fastlzma2 produce byte-identical streams; the uf-lzma2 row uses Igor Pavlov's assembler LZMA decoder (+36-48% decode over the C decoder in lzbench's fastlzma2 build).
- **memlz** is a compression-speed codec (~0.9 GB/s both ways on Silesia) with a worse ratio than lz4; it marks the fast end of the field.

- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 4.6 points smaller than lz5 HC -15 on Silesia (12.6 on AIT without D), and 21 points smaller than lz4 on Silesia. lz5 HC -15 decodes 1.5-2.4x faster than the seq engine; for that speed class use `--hc`.
- **Against zstd.** On AIT without D lz6 -15 is 1.4 points ahead of zstd -19. On Silesia lz6 -15 is 1.6 points behind zstd -19 and decodes 1.6x slower (it was 2.0x before seq v2). lz6 -15 decodes a third faster than brotli -11 (493 vs 366 MB/s), which is 2.8 points smaller. The remaining Silesia losses concentrate in mozilla, sao and ooffice, where literals do not compress for a byte-context model.
- **Against lizard.** lz6 -15 is 2.1 points smaller on Silesia (7.6 on AIT without D). lizard -49 decodes 2.35x faster.
- **Against misa77.** It is a different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and ~16 points worse ratio than lz6 -15 on Silesia (it decodes ~10x faster).

## Decoder progress

Same harness, same machine. lz6 decode MB/s through the v1.6.4-pre work:

| | v1.6.3-pre | decoder rewrite | seq v2 |
|---|---:|---:|---:|
| Silesia -15 | 274 | 399 | **493** |
| Silesia -9 | 239 | 356 | **451** |
| Silesia -2 | 255 | 364 | **446** |
| Silesia -1 | 260 | 372 | **438** |

AIT is left out of this table: its v1.6.3-pre numbers were measured without file D (the parser bug above), so they are not comparable with the later columns.

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]].
