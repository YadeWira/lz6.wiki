# Benchmarks

> **Level numbers.** The measurements on this page use the seq level numbers of v1.6.11-pre. v1.6.12-pre renumbered them: the old `-N` is `-(N-2)` now for N >= 3 (old `-3` = `-1`, old `-15` = `-13`) and the old `-2` and `-1` are `--fast=1` and `--fast=2` (a smaller, slower fast tier now: 30.45% and 32.56% on Silesia). See [[Getting-Started]].

**Harness.** [lzbench](https://github.com/inikep/lzbench) 2.x, one thread (`-t1,1`), memory-to-memory, per file, on 2x Xeon E5-2697A v4 @ 2.60GHz. lz6 and lz5 are built in as lzbench plugins (`bakeoff/lzbench_lz6.patch`), so every codec is timed by the same loop with the same round-trip verification. Rerun with `bakeoff/run_vs_codecs.sh`.

- **Silesia** (212 MB, 12 files): external, never used for tuning.
- **AIT A-H** (13 MB, 8 files): the training set.

Full sweep of 2026-10-01, v1.6.9-pre, pinned to one core (a first unpinned run on the shared machine was 10-25% slow for every codec and was discarded); the fastlzma2/uf-lzma2/memlz rows are from the 2026-09-22/23 runs on the same machine (uf-lzma2 1.3/1.4 give the same bytes on this path, per its author). The machine is shared, so treat decode speeds as ±5%.

## Update 2026-12-20: v2.5.0, faster seq `-14` and `-15`

No format change; `-15` writes the same bytes as 2.4.0, `-14` the same except on data that keeps a normal block. Same harness, 2.4.0 measured again in the same session. Ratio in %, speeds in MB/s:

| level | Silesia 2.4.0 | Silesia 2.5.0 | enc 2.4.0 -> 2.5.0 | dec 2.4.0 -> 2.5.0 | AIT 2.4.0 | AIT 2.5.0 | enc | dec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `-14` | 22.55 | 22.56 | 0.69 -> 1.12 | 117 -> 116 | 43.48 | 43.50 | 0.78 -> 1.22 | 98 -> 94 |
| `-15` | 22.23 | 22.23 | 0.40 -> 0.52 | 114 -> 110 | 43.30 | 43.30 | 0.29 -> 0.31 | 77 -> 79 |

- Levels 14 and 15 run the LZMA-style parse first and their seq coding only where it may win: data whose byte lanes differ strongly (planes: mr, x-ray, AIT E, F, G) and data the LZMA-style parse leaves above 45% (AIT A, E, F, x-ray). `-14` no longer codes a normal block a second time with 2 passes (x-ray 18 KB larger, decoding at 473 MB/s instead of 545). The match finder and the optimal parse compare 8 bytes at a time.
- The decode differences of `-15` (same bytes) show the noise of the run: about 4%.
- Command line, `-14 -B5` on silesia.tar: 48,640,558 bytes (22.95%), 185.0 s on one thread and 26.6 s on 16 (2.4.0: 284.5 s and 41.5 s); decoding 2.012 s and 0.379 s (2.4.0: 1.967 s and 0.378 s).

## Update 2026-12-19: v2.4.0, seq `-14` and `-15`, `--hc -11` to `-14`

v2.4.0 has no format change: seq `-14` and `--hc -11` to `-14` write other bytes, `-15` and every other mode the same bytes as v2.3.0. Same harness (lzbench, one thread on CPU 44, two passes in opposite order, best of both, the machine quiet), 2.3.0 measured again in the same session. Ratio in %, speeds in MB/s:

| level | Silesia 2.3.0 | Silesia 2.4.0 | enc 2.3.0 -> 2.4.0 | dec 2.3.0 -> 2.4.0 | AIT 2.3.0 | AIT 2.4.0 | enc | dec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `-14` | 23.38 | 22.55 | 0.84 -> 0.71 | 120 -> 120 | 43.82 | 43.48 | 1.63 -> 0.77 | 97 -> 97 |
| `-15` | 22.23 | 22.23 | 0.14 -> 0.39 | 109 -> 113 | 43.30 | 43.30 | 0.20 -> 0.29 | 78 -> 79 |
| `--hc -11` | 31.60 | 31.35 | 16.6 -> 14.7 | 2,125 -> 2,102 | 59.58 | 59.51 | 17.9 -> 17.1 | 2,334 -> 2,328 |
| `--hc -12` | 31.35 | 31.25 | 13.0 -> 12.3 | 2,119 -> 2,107 | 59.44 | 59.44 | 15.8 -> 15.7 | 2,350 -> 2,348 |
| `--hc -13` | 30.51 | 30.23 | 7.1 -> 7.0 | 2,099 -> 2,146 | 59.22 | 59.19 | 10.3 -> 10.8 | 2,271 -> 2,330 |
| `--hc -14` | 29.76 | 29.71 | 5.5 -> 5.3 | 2,111 -> 2,127 | 58.74 | 58.74 | 7.8 -> 7.3 | 2,341 -> 2,312 |

- `-14` tries level 15's LZMA-style parse (shorter search) next to its own seq coding and keeps the smaller; against a normal block the adaptive coding must save 1/32, so x-ray and AIT A and E keep normal blocks and decode as fast as before. It is now 2.0% smaller than xz -9 on Silesia (23.02%). The files whose normal block stays are coded three times, hence the slower compression on AIT.
- `-15` drops work that never changed the result (re-parses of the seq-priced coding, the lc 3 pb 2 parse, the adaptive-priced coding unless the seq coding is within 1/128): same bytes, 2.7 times as fast to compress on Silesia.
- `--hc -11` to `-14`: longer sufficient lengths (96, 128, 192, 256) and deeper search; repetitive text gains most (nci -11% at `-11`).
- Command line, `-14 -B5` on silesia.tar: 48,637,156 bytes (22.95%; 2.3.0: 50,848,517, 23.99%), 294.1 s on one thread and 42.2 s on 16 (2.3.0: 217.7 s and 33.4 s); decoding 2.136 s and 0.396 s (2.3.0: 1.997 s and 0.361 s).

## Update 2026-12-17: v2.3.0, the `--hc` levels that changed

v2.3.0 changes only the hc v2 encoder (no format change): levels 1-6, 11 and 12 write other bytes, every other mode the same bytes as v2.2.0. Same harness as the next section (lzbench, one thread on CPU 44, two passes in opposite order, best of both, the machine quiet), 2.2.0 measured again in the same session. Ratio in %, speeds in MB/s:

| level | Silesia 2.2.0 | Silesia 2.3.0 | enc 2.2.0 -> 2.3.0 | dec 2.2.0 -> 2.3.0 | AIT 2.2.0 | AIT 2.3.0 | enc | dec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `--hc -1` | 52.26 | 52.16 | 688 -> 635 | 2,376 -> 2,353 | 76.00 | 76.00 | 842 -> 787 | 2,929 -> 2,930 |
| `--hc -2` | 47.09 | 46.99 | 518 -> 484 | 2,412 -> 2,418 | 71.23 | 71.22 | 663 -> 620 | 3,161 -> 3,139 |
| `--hc -3` | 44.35 | 44.24 | 391 -> 392 | 2,174 -> 2,221 | 69.44 | 69.44 | 539 -> 526 | 2,917 -> 2,883 |
| `--hc -4` | 38.04 | 38.03 | 207 -> 204 | 2,106 -> 2,110 | 65.35 | 65.35 | 198 -> 194 | 2,311 -> 2,304 |
| `--hc -5` | 37.03 | 37.02 | 184 -> 181 | 2,072 -> 2,070 | 64.96 | 64.96 | 175 -> 167 | 2,394 -> 2,389 |
| `--hc -6` | 35.10 | 35.10 | 110 -> 109 | 2,059 -> 2,053 | 62.46 | 62.46 | 114 -> 110 | 2,361 -> 2,356 |
| `--hc -11` | 32.17 | 31.60 | 18.6 -> 16.7 | 2,089 -> 2,134 | 59.74 | 59.58 | 21.1 -> 18.2 | 2,372 -> 2,326 |
| `--hc -12` | 31.83 | 31.35 | 14.2 -> 13.0 | 2,094 -> 2,131 | 59.63 | 59.44 | 18.0 -> 15.9 | 2,392 -> 2,351 |

- Levels 11-12: a second match table for the longer matches of text (webster and dickens 4.7% and 3.2% smaller). Levels 1-6: repeats that lie megabytes back in a block are found again (a repeat of random data in a 16 MiB block costs at most 30 bytes, up to 12.6 MB in 2.2.0); they do not show on these sets, whose files have few such repeats.
- On data that does not compress, `--hc -1` and `-2` compress 20-30% slower than 2.2.0 (AIT A: 3,600 -> 2,500-2,900 MB/s).
- Command line, `--hc -1 -B5` on silesia.tar: 110,562,145 bytes (52.17%), 0.50 s on one thread and 0.28 s on 16 (2.2.0: 0.45 s and 0.26 s in the same session); decoding 0.195 s and 0.153 s, the same as 2.2.0 (10 alternating runs each).

## Update 2026-12-17: speeds of v2.2.0

[lzbench](https://github.com/inikep/lzbench) built with the v2.2.0 library (`lz6` is the seq codec, `lz6hc2` is hc v2 in blocks of 16 MiB), one thread pinned to CPU 44, two passes in opposite order, best of both per file, 2026-12-16/17. Each run waited for a quiet machine (at most 4 other busy CPUs, CPU 44 and its sibling idle); a run that found load was repeated (1 of 152). Group speed = total bytes over total time. v2.0.2 was measured again in the same session as the anchor.

**seq levels**

| level | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| `-1` | 27.70 | 53 | 963 | 46.16 | 63 | 1,087 |
| `-2` | 27.13 | 41 | 957 | 46.13 | 33.4 | 1,099 |
| `-3` | 26.67 | 33.6 | 993 | 45.75 | 30.8 | 1,079 |
| `-4` | 26.40 | 25.8 | 1,018 | 45.70 | 29.1 | 1,082 |
| `-5` | 26.25 | 23.5 | 1,004 | 45.68 | 27.7 | 1,080 |
| `-6` | 26.01 | 11.7 | 1,015 | 45.61 | 12.2 | 1,107 |
| `-7` | 25.41 | 6.8 | 957 | 45.22 | 7.8 | 1,069 |
| `-8` | 24.38 | 4 | 1,026 | 44.89 | 6.3 | 1,103 |
| `-9` | 24.25 | 3.4 | 1,026 | 44.87 | 6.3 | 1,076 |
| `-10` | 24.14 | 3.4 | 1,040 | 44.87 | 6.2 | 1,101 |
| `-11` | 23.96 | 2.6 | 1,026 | 44.85 | 4.9 | 1,071 |
| `-12` | 23.89 | 1.3 | 1,021 | 44.81 | 3 | 1,090 |
| `-13` | 23.86 | 1.1 | 1,032 | 44.80 | 2.4 | 1,092 |
| `-14` | 23.38 | 0.87 | 125 | 43.82 | 1.6 | 99 |
| `-15` | 22.23 | 0.16 | 116 | 43.30 | 0.20 | 78 |

**hc v2 (`--hc`)**

| level | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| `--hc -1` | 52.26 | 670 | 2,340 | 76.00 | 843 | 2,934 |
| `--hc -2` | 47.09 | 529 | 2,444 | 71.23 | 672 | 3,151 |
| `--hc -3` | 44.35 | 402 | 2,216 | 69.44 | 544 | 2,902 |
| `--hc -4` | 38.04 | 211 | 2,132 | 65.35 | 200 | 2,311 |
| `--hc -5` | 37.03 | 181 | 2,052 | 64.96 | 172 | 2,392 |
| `--hc -6` | 35.10 | 109 | 2,055 | 62.46 | 114 | 2,361 |
| `--hc -7` | 34.52 | 102 | 2,022 | 62.07 | 106 | 2,317 |
| `--hc -8` | 34.01 | 77.5 | 2,083 | 61.92 | 58.4 | 2,409 |
| `--hc -9` | 33.60 | 33.2 | 2,058 | 60.85 | 32.8 | 2,276 |
| `--hc -10` | 32.66 | 24.4 | 2,044 | 60.17 | 26 | 2,302 |
| `--hc -11` | 32.17 | 18.4 | 2,080 | 59.74 | 21.2 | 2,367 |
| `--hc -12` | 31.83 | 14.1 | 2,087 | 59.63 | 18.2 | 2,391 |
| `--hc -13` | 30.51 | 7.9 | 2,181 | 59.22 | 11.3 | 2,342 |
| `--hc -14` | 29.76 | 5.7 | 2,170 | 58.74 | 7.9 | 2,347 |
| `--hc -15` | 29.48 | 2.7 | 2,158 | 58.68 | 7 | 2,350 |

**Others, same session**

| codec | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| xz 5.8.3 -9 | 23.02 | 2.6 | 112 | 45.92 | 3.4 | 56 |
| lzma 26.01 -9 | 23.00 | 2.7 | 86 | 46.00 | 4.4 | 44 |
| fastlzma2 1.0.1 -10 | 22.97 | 3.9 | 88 | 45.50 | 5.8 | 40 |
| uf-lzma2 -10 | 22.97 | 3.9 | 120 | 45.50 | 5.7 | 55 |
| uf-lzma2 -11 | 22.88 | 1.3 | 121 | 44.13 | 1.9 | 54 |

**Against v2.0.2, same session**

| level | | size | enc MB/s | dec MB/s |
|---|---|---:|---:|---:|
| `-1` | Silesia | -0.75% | 55.5 -> 53.0 (-4.5%) | 965 -> 963 (-0.2%) |
| `-1` | AIT | -0.10% | 64.0 -> 63.0 (-1.7%) | 1064 -> 1087 (+2.2%) |
| `-8` | Silesia | -1.78% | 4.2 -> 4.0 (-6.2%) | 1017 -> 1026 (+0.9%) |
| `-8` | AIT | -0.37% | 6.5 -> 6.3 (-3.2%) | 1081 -> 1103 (+2.0%) |
| `-13` | Silesia | -1.35% | 0.88 -> 1.1 (+26.1%) | 1034 -> 1032 (-0.2%) |
| `-13` | AIT | -0.21% | 1.9 -> 2.4 (+30.3%) | 1059 -> 1092 (+3.1%) |

Levels 1-8 compress 2-6% slower than in v2.0.2 (the price of the smaller output: more repeat-offset candidates and prices that follow the block), `-13` 26-30% faster; decoding is unchanged within the noise. The "compression time 1.046 at most" of the 2026-12-16 section came from 7 files on a loaded machine; this table supersedes it.

**Multithreaded command line**, `silesia.tar` (211,938,580 bytes), the static release binary, 1 thread on CPU 0 against 16 threads on CPUs 0-15, wall time, best of 3 (one run for `-8`, `-13`, `-14` and `--hc -15`); decode best of 3 of the 1-thread file. The 16-thread file is byte-identical to the 1-thread one in every row.

| level | size | 1 thread | 16 threads | speed-up | decode 1T | decode 16T |
|---|---:|---:|---:|---:|---:|---:|
| `-1 -B5` | 60,611,031 (28.60%) | 4.54 s | 1.05 s | 4.3x | 0.332 s | 0.155 s |
| `-3 -B5` | 57,729,625 (27.24%) | 6.54 s | 1.38 s | 4.7x | 0.328 s | 0.154 s |
| `-8 -B5` | 53,167,080 (25.09%) | 46.31 s | 9.69 s | 4.8x | 0.327 s | 0.147 s |
| `-13 -B5` | 52,162,653 (24.61%) | 160.47 s | 28.26 s | 5.7x | 0.320 s | 0.154 s |
| `-14 -B5` | 50,848,517 (23.99%) | 205.02 s | 33.08 s | 6.2x | 1.938 s | 0.351 s |
| `--fast=2 -B5` | 69,293,254 (32.69%) | 1.99 s | 0.54 s | 3.7x | 0.345 s | 0.152 s |
| `-1` | 59,209,875 (27.94%) | 4.63 s | 1.47 s | 3.1x | 0.349 s | 0.185 s |
| `-3` | 57,183,541 (26.98%) | 7.00 s | 2.26 s | 3.1x | 0.344 s | 0.182 s |
| `--hc -1 -B5` | 110,768,028 (52.26%) | 0.46 s | 0.28 s | 1.6x | 0.198 s | 0.177 s |
| `--hc -9 -B5` | 71,389,356 (33.68%) | 6.61 s | 1.31 s | 5.0x | 0.203 s | 0.132 s |
| `--hc -15 -B5` | 62,928,852 (29.69%) | 79.16 s | 11.75 s | 6.7x | 0.206 s | 0.150 s |

## Update 2026-12-16: sizes of v2.2.0

Library, one block per file. Silesia: 12 files, 211,938,580 bytes. AIT: 7 files (D left out), 11,136,308 bytes.

| level | Silesia | % | AIT | % |
|---|---:|---:|---:|---:|
| `-1` | 58,699,140 | 27.70% | 5,140,435 | 46.16% |
| `-2` | 57,505,438 | 27.13% | 5,136,800 | 46.13% |
| `-3` | 56,530,991 | 26.67% | 5,094,728 | 45.75% |
| `-4` | 55,962,045 | 26.40% | 5,089,684 | 45.70% |
| `-5` | 55,634,931 | 26.25% | 5,087,543 | 45.68% |
| `-6` | 55,118,856 | 26.01% | 5,078,732 | 45.61% |
| `-7` | 53,857,743 | 25.41% | 5,035,995 | 45.22% |
| `-8` | 51,669,445 | 24.38% | 4,998,793 | 44.89% |
| `-9` | 51,386,505 | 24.25% | 4,997,065 | 44.87% |
| `-10` | 51,171,099 | 24.14% | 4,996,349 | 44.87% |
| `-11` | 50,771,918 | 23.96% | 4,994,436 | 44.85% |
| `-12` | 50,626,403 | 23.89% | 4,989,638 | 44.81% |
| `-13` | 50,565,009 | 23.86% | 4,989,291 | 44.80% |
| `-14` | 49,553,172 | 23.38% | 4,880,439 | 43.82% |
| `-15` | 47,108,974 | 22.23% | 4,821,470 | 43.30% |

Against v2.1.0, Silesia: `-1` -0.75%, `-2` and `-3` -0.55%, `-4` -0.37%, `-5` -0.54%, `-6` -0.57%, `-7` -1.10%, `-8` -1.78%, `-9` -1.83%, `-10` -1.31%, `-11` -1.34%, `-12` -1.33%, `-13` -1.35%. AIT: -0.06% to -0.39%.

**Speed of levels 1-13**, relative to v2.1.0 on 7 files: compression time 0.82 (`-13`) to 1.046 (`-6`), decoding time 0.95 to 1.02, which is within the noise of a loaded machine. Measured again on a quiet machine on 2026-12-17: see the section above.

**Levels 14 and 15.** Compression CPU time on Silesia: 275 s at `-13`, 346 s at `-14`, 1,856 s at `-15` (shared CPUs, load 7-17). They decode around 90 MB/s, 0.99 times the speed of liblzma 5.8 on the same streams.

**hc v2 (`--hc`) against lz5-ex 1.5.6**, same level, blocks of 16 MiB, in-process, one core of the same Xeon:

| | Silesia | AIT |
|---|---|---|
| size | 0.93% (`-3`) to 5.46% (`-8`) smaller | 0.16% (`-14`) to 1.81% (`-2`) smaller |
| compression cycles | at most 0.94 of lz5-ex's (`-4`) | as low as 0.42 (`-7`), always below 1 |
| decoding speed, times seq `-1` (lowest level, gcc 14) | 2.34 (`-7`) | 2.19 (`-9`) |

The decoding figures are group totals and come from one pass. Some files are below twice: x-ray and AIT A and G at levels 4-15. On AIT the incompressible files E and F raise the total.

## Update 2026-11-12 (later): tables of the v2.0.2 tree

v2.0.2 fixes encoder choices (no format change): see [[Home]]. Same method as the section below; lz6 rows measured 2026-11-12 on CPU 44, two passes in opposite order.

| codec | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| lz6 -13 | 24.18 | 0.89 | 1045 | 44.90 | 1.9 | 1057 |
| lz6 -10 | 24.46 | 3.4 | 1048 | 45.02 | 6.6 | 1078 |
| lz6 -8 | 24.82 | 4.3 | 1033 | 45.06 | 6.8 | 1078 |
| lz6 -6 | 26.16 | 12.6 | 1053 | 45.65 | 13.9 | 1068 |
| lz6 -3 | 26.82 | 36.1 | 1031 | 45.78 | 34.0 | 1073 |
| lz6 -1 | 27.91 | 58.9 | 994 | 46.21 | 67.1 | 1086 |
| xz 5.8.3 -9 | 23.02 | 2.7 | 114 | 45.92 | 3.5 | 57 |
| lzma 26.01 -9 | 23.00 | 2.8 | 86 | 46.00 | 4.5 | 44 |
| fastlzma2 1.0.1 -10 | 22.97 | 3.9 | 88 | 45.50 | 5.9 | 41 |
| uf-lzma2 1.1.0 -10 | 22.97 | 3.9 | 123 | 45.50 | 5.9 | 56 |
| uf-lzma2 1.1.0 -11 | 22.88 | 1.3 | 122 | 44.13 | 2.0 | 56 |

**Every level against v2.0.1**, Silesia (12 files, library, one block per file), bytes: `--fast=2` 67,878,878 -> 67,682,356 (-0.29%); `--fast=1` 63,930,856 -> 63,766,009 (-0.26%); `-1` 59,313,066 -> 59,142,005 (-0.29%); `-2` -0.77%; `-3` 57,289,006 -> 56,843,753 (-0.78%); `-4` -0.83%; `-5` -0.83%; `-6` -0.80%; `-7` -0.78%; `-8` 53,029,266 -> 52,603,964 (-0.80%); `-9` -0.81%; `-10` -0.82%; `-11` -0.83%; `-12` -0.83%; `-13` 51,683,107 -> 51,255,146 (-0.83%). The gain is mr (the plane stride: 2.4% at -1, 12% from -2 up) and x-ray (1.5%). AIT: -0.08% at every level. Times (CPU 44, interleaved with v2.0.1, one compression and best of 5 decompressions per file): compression -0.3% to +1.1% per level (+2.8% at -4), decompression -3.7% to +2.7%: no difference beyond the noise of that run.

**Multithreaded command line**, `silesia.tar`, same method as below, the static release binary:

```
start 19:06:56 load 1.64 1.54 1.97 2/4618 936724 LZ6 command line interface 64-bit v2.0.2 by Y.Collet & P.Skibinski (Nov 12 2026)
--fast=2 -B5 size=69636484 (same) comp 1T=1.858s 16T=0.564s dec 1T=0.342s 16T=0.163s load=1.74 1.56 1.97
-1 -B5 size=61103921 (same) comp 1T=4.193s 16T=1.132s dec 1T=0.330s 16T=0.168s load=1.54 1.53 1.95
-3 -B5 size=58065636 (same) comp 1T=6.083s 16T=1.402s dec 1T=0.321s 16T=0.171s load=2.46 1.73 2.00
-8 -B5 size=54225715 (same) comp 1T=42.220s 16T=9.280s dec 1T=0.336s 16T=0.174s load=2.27 1.83 2.01
-13 -B5 size=52887136 (same) comp 1T=200.443s 16T=33.937s dec 1T=0.327s 16T=0.163s load=4.97 2.95 2.37
-1 size=59702646 (same) comp 1T=4.249s 16T=1.517s dec 1T=0.348s 16T=0.196s load=4.14 2.91 2.37
-3 size=57523786 (same) comp 1T=6.496s 16T=2.184s dec 1T=0.315s 16T=0.204s load=3.19 2.82 2.37
done 19:18:39 load 3.19 2.82 2.37 3/4571 948933
```

**Inputs the fixes were made for** (library, one block; v2.0.1 -> v2.0.2): 8 MiB of silesia.tar starting inside mozilla, -1: 8,388,613 (stored) -> 4,519,344; 12 MB of gzip output followed by 4 MB of osdb, -1: 16,777,221 (stored) -> 13,966,560; 4 MiB of dickens as UTF-16, -9: 2,112,045 -> 1,373,558, -13: -> 1,235,660; mr, -7: 3,036,900 -> 2,676,528; 12 MB of noise followed by 4 MB of 4-bit symbols, -2: 16,777,221 -> 14,737,745.

## Update 2026-11-12: tables of the v2.0.0 tree (one thread and 16 threads)

**v2.0.1** changes only `-1` (row slots capped at 2^21): lzbench Silesia 27.99% at 54.8 MB/s encode, 960 MB/s decode (the `-1` rows of the two tables below are v2.0.1; v2.0.0 had 27.87% at 53.0 MB/s in lzbench and 59,059,749 bytes, -3% compression time, in the per-level table, whose v2.0.1 time comes from a separate interleaved run against v1.7.1); AIT unchanged. Command line, `silesia.tar`: `-1 -B5` 61,205,966 bytes, 4.01 s one thread, 1.14 s 16 threads; `-1` 59,909,023 bytes, 4.16 s and 1.61 s.

v2.0.0 writes seq format 2 (table epochs) and runs a new level ladder: see [[Home]] and `NEWS`.

**One thread**, lzbench in memory, CPU 44, two passes in opposite order (best of both), 2026-11-12 (lz6 rows; the other rows are those of 2026-10-28, same machine and harness), the 12 files of Silesia and AIT A, B, C, E, F, G, H (AIT D left out). The lzbench label of lz6 is stale. The library is compiled as in the release (`lz6seq.c` at -O2).

| codec | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| lz6 -13 | 24.39 | 0.86 | 1039 | 44.94 | 2.0 | 1056 |
| lz6 -10 | 24.67 | 2.9 | 954 | 45.06 | 6.2 | 1058 |
| lz6 -8 | 25.02 | 4.1 | 1023 | 45.10 | 7.0 | 1077 |
| lz6 -6 | 26.37 | 10.6 | 972 | 45.68 | 13.6 | 1048 |
| lz6 -3 | 27.03 | 34.4 | 1011 | 45.82 | 35.9 | 1074 |
| lz6 -1 (v2.0.1) | 27.99 | 54.8 | 960 | 46.24 | 71.6 | 1086 |
| xz 5.8.3 -9 | 23.02 | 2.7 | 114 | 45.92 | 3.5 | 57 |
| lzma 26.01 -9 | 23.00 | 2.8 | 86 | 46.00 | 4.5 | 44 |
| fastlzma2 1.0.1 -10 | 22.97 | 3.9 | 88 | 45.50 | 5.9 | 41 |
| uf-lzma2 1.1.0 -10 | 22.97 | 3.9 | 123 | 45.50 | 5.9 | 56 |
| uf-lzma2 1.1.0 -11 | 22.88 | 1.3 | 122 | 44.13 | 2.0 | 56 |

Against v1.7.1 in the same table: `-13` 24.87 -> 24.39% (AIT 45.35 -> 44.94%, now below xz, lzma, fast-lzma2 and uf-lzma2 -10), 0.63 -> 0.86 MB/s encode, 1121 -> 1039 MB/s decode; `-10` 25.00 -> 24.67%; `-8` 25.42 -> 25.02%; `-6` 26.44 -> 26.37% at 7.3 -> 10.6 MB/s; `-3` 27.35 -> 27.03% at 28.5 -> 34.4 MB/s; `-1` 28.33 -> 27.87%, 1094 -> 966 MB/s decode.

**Every level against v1.7.1**, Silesia (12 files), the library in one call per file (no CLI blocks), sizes of the release tree; times on CPU 44, compression one run, decompression best of 5, with the build just before the epoch decisions became integer (same ladder, sizes within 0.01%), and lz6seq.c at -O3 (the release's -O2 adds a few points to the decompression time: 7-13% in the table above):

| level | 1.7.1 | 2.0.0 | size | compression time | decompression time |
|---|---:|---:|---:|---:|---:|
| `--fast=2` | 69,014,489 | 67,878,878 | -1.65% | 1.8 -> 1.7 s (-5%) | +5.6% |
| `--fast=1` | 64,539,555 | 63,930,856 | -0.94% | 2.1 -> 2.1 s (-1%) | +6.8% |
| `-1` (v2.0.1) | 60,040,610 | 59,313,066 | -1.21% | 3.80 -> 3.56 s (-6%) | +2.7% |
| `-2` | 58,610,860 | 58,272,638 | -0.58% | 6.3 -> 5.6 s (-11%) | +4.3% |
| `-3` | 57,958,573 | 57,289,006 | -1.16% | 9.0 -> 6.6 s (-27%) | +2.8% |
| `-4` | 57,715,688 | 56,638,469 | -1.87% | 8.7 -> 7.8 s (-10%) | +1.0% |
| `-5` | 57,181,274 | 56,401,036 | -1.36% | 17.9 -> 9.2 s (-48%) | +1.4% |
| `-6` | 56,041,455 | 55,880,680 | -0.29% | 29.6 -> 17.1 s (-42%) | -5.3% |
| `-7` | 55,268,936 | 54,886,515 | -0.69% | 44.1 -> 30.9 s (-30%) | +4.0% |
| `-8` | 53,871,603 | 53,029,266 | -1.56% | 57.4 -> 53.8 s (-6%) | -1.2% |
| `-9` | 53,396,623 | 52,771,140 | -1.17% | 64.5 -> 57.8 s (-10%) | +3.3% |
| `-10` | 52,994,993 | 52,277,518 | -1.35% | 80.6 -> 64.3 s (-20%) | +0.7% |
| `-11` | 52,820,385 | 51,891,820 | -1.76% | 167.7 -> 82.5 s (-51%) | -1.7% |
| `-12` | 52,766,087 | 51,737,779 | -1.95% | 255.9 -> 176.8 s (-31%) | +6.9% |
| `-13` | 52,710,163 | 51,683,107 | -1.95% | 356.0 -> 256.2 s (-28%) | -1.3% |

AIT (7 files), sizes: -0.71% (`--fast=2`), -0.62%, -0.86% (`-1`), -0.10% (`-2`), -0.81%, -0.89%, -0.75%, -0.27% (`-6`), -0.41%, -0.89% (`-8`), -0.86%, -0.86%, -0.75%, -0.86%, -0.90% (`-13`).

**Multithreaded command line**, `silesia.tar` (211,957,760 bytes), wall time, 1 thread on CPU 0 against 16 threads on CPUs 0-15, best of 3 (one run for the compression at `-8` and `-13`), 2026-11-12, the static release binary. `-B5` rows have 16 MB blocks; the last two rows use the default block size. Raw output of `mt.sh`:

```
start 13:01:22 load 3.82 3.81 3.93 3/4589 373975 LZ6 command line interface 64-bit v2.0.0 by Y.Collet & P.Skibinski (Nov 12 2026)
--fast=2 -B5 size=69764776 (same) comp 1T=1.838s 16T=0.555s dec 1T=0.348s 16T=0.165s load=3.69 3.79 3.92
-1 -B5 size=61018959 (same) comp 1T=4.377s 16T=1.336s dec 1T=0.322s 16T=0.158s load=3.76 3.80 3.93
-3 -B5 size=58458156 (same) comp 1T=6.231s 16T=1.445s dec 1T=0.317s 16T=0.167s load=3.71 3.77 3.91
-8 -B5 size=54611400 (same) comp 1T=45.731s 16T=9.254s dec 1T=0.333s 16T=0.157s load=3.78 3.76 3.89
-13 -B5 size=53275008 (same) comp 1T=206.701s 16T=34.321s dec 1T=0.328s 16T=0.155s load=5.62 4.18 3.91
-1 size=59801819 (same) comp 1T=4.597s 16T=1.669s dec 1T=0.330s 16T=0.199s load=4.67 4.07 3.88
-3 size=57999248 (same) comp 1T=6.611s 16T=2.230s dec 1T=0.320s 16T=0.179s load=3.66 3.87 3.82
done 13:13:37 load 3.66 3.87 3.82 4/4564 386709
```

Against v1.7.1 (the section below): every row 1.2-3.7% smaller (`-13 -B5` 55,054,696 -> 53,275,008); one-thread compression from 25% faster (`-13 -B5` 274.8 -> 206.7 s) to level (`--fast=2 -B5`, `-1`); the `-1` row reads 4.40 -> 4.60 s here, but the two runs are 14 days apart on a shared CPU 0, and interleaved on CPU 44 (both binaries alternated, 3 rounds, best of each) v2.0.0 is 2% faster at `-1` (4.60 -> 4.51 s), 1% at `-1 -B5` and 15% at `-3` (7.69 -> 6.51 s); one-thread decode 5-13% slower in wall time; 16 threads write the same bytes as one.

## Update 2026-10-29: tables of the v1.7.1 tree (one thread and 16 threads)

**One thread**, lzbench in memory, CPU 44, two passes in opposite order (best of both), 2026-10-28, the 12 files of Silesia and AIT A, B, C, E, F, G, H (AIT D left out); lz6 is the v1.7.1 tree (the seq levels `-1`..`-13`; the lzbench label is stale). Sizes are exact; the zpaq and RAR rows are in the README (2026-10-19).


| codec | Silesia % | enc MB/s | dec MB/s | AIT % | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| lz6 -13 | 24.87 | 0.6 | 1121 | 45.35 | 1.6 | 1091 |
| lz6 -10 | 25.00 | 2.6 | 1127 | 45.45 | 5.6 | 1111 |
| lz6 -8 | 25.42 | 3.9 | 1112 | 45.50 | 7.1 | 1114 |
| lz6 -6 | 26.44 | 7.3 | 1063 | 45.80 | 9.0 | 1070 |
| lz6 -3 | 27.35 | 28.5 | 1138 | 46.20 | 35.2 | 1123 |
| lz6 -1 | 28.33 | 52.3 | 1094 | 46.64 | 73.9 | 1141 |
| xz 5.8.3 -9 | 23.02 | 2.7 | 114 | 45.92 | 3.5 | 57 |
| lzma 26.01 -9 | 23.00 | 2.8 | 86 | 46.00 | 4.5 | 44 |
| fastlzma2 1.0.1 -10 | 22.97 | 3.9 | 88 | 45.50 | 5.9 | 41 |
| uf-lzma2 1.1.0 -10 | 22.97 | 3.9 | 123 | 45.50 | 5.9 | 56 |
| uf-lzma2 1.1.0 -11 | 22.88 | 1.3 | 122 | 44.13 | 2.0 | 56 |

**Multithreaded command line**, `silesia.tar` (211,957,760 bytes), wall time, 1 thread on CPU 0 against 16 threads on CPUs 0-15, best of 3 (one run for the compression at `-8` and `-13`), 2026-10-29. `-B5` rows have 16 MB blocks; the last two rows use the default block size (`-B7`, content-segmented). Raw output of the script `mt.sh`:

```
start 00:05:27 load 0.63 2.22 7.35 1/3635 653262 LZ6 command line interface 64-bit v1.7.0 by Y.Collet & P.Skibinski (Oct 29 2026)
--fast=2 -B5 size=72410796 (same) comp 1T=1.836s 16T=0.543s dec 1T=0.309s 16T=0.168s load=0.85 2.21 7.29
-1 -B5 size=62978622 (same) comp 1T=4.381s 16T=1.287s dec 1T=0.291s 16T=0.156s load=1.54 2.25 7.16
-3 -B5 size=60261235 (same) comp 1T=6.743s 16T=1.683s dec 1T=0.291s 16T=0.172s load=2.17 2.34 7.01
-8 -B5 size=56256114 (same) comp 1T=46.834s 16T=9.794s dec 1T=0.316s 16T=0.165s load=2.18 2.21 6.41
-13 -B5 size=55054696 (same) comp 1T=274.758s 16T=44.899s dec 1T=0.305s 16T=0.159s load=4.87 2.85 4.44
-1 size=60649670 (same) comp 1T=4.397s 16T=1.781s dec 1T=0.308s 16T=0.195s load=3.63 2.71 4.36
-3 size=58681628 (same) comp 1T=7.340s 16T=2.984s dec 1T=0.300s 16T=0.188s load=2.78 2.65 4.26
done 00:20:33 load 2.78 2.65 4.26 2/3628 658361
```

Note on the default block size: the CLI cuts a file into content segments of at least 4 MB; raising the minimum to 64 MB made single large files up to 38% smaller but `silesia.tar` 4-5% larger (`-1`: 60,649,670 -> 63,978,858 bytes), so the 4 MB minimum stays (v1.7.0 behaviour). A better rule (cut only where the next window shares little with the open segment) is open.

## Update 2026-10-24: v1.7.0, the first stable release

For ordinary inputs the compressed bytes are those of v1.6.15-pre (163 inputs x 11 options identical). Against **v1.6.11-pre**, the first release of the present format: exact user-mode cycles of decoding the stream each version's own encoder writes at the equivalent level (the old `-N` is the new `-(N-2)`), 5 Silesia files, CPU 44, best of 5 interleaved rounds, the whole command line.

| level now | decode cycles | per byte | output size |
|---|---:|---:|---:|
| `--fast=2` | -3.2% | 7.95 -> 7.70 | -1.3% |
| `--fast=1` | -2.8% | 8.06 -> 7.84 | -2.9% |
| `-1` | -0.9% | 7.69 -> 7.62 | -1.0% |
| `-3` | -0.5% | 7.70 -> 7.67 | -1.6% |
| `-5` | -1.1% | 7.73 -> 7.65 | -1.9% |
| `-8` | -2.7% | 7.78 -> 7.57 | -2.1% |
| `-13` | -1.1% | 7.63 -> 7.55 | -2.5% |

Single files vary by a few per cent (slowest: `xml` at `-3`, +3.9%; `ooffice` at `-13`, +4.0%). The plain block decoder (`-0`, `--hc`) runs 0.0-0.6% fewer instructions than v1.6.15-pre's, cycles within the noise. Encoding a block with the entropy of random data: ~260 ms -> 0.4 ms.

## Update 2026-10-24: v1.6.15-pre, levels -1 and -8 retuned

Encoder only: no format change and no decoder change; the fast tier and levels `-2` to `-7` and `-9` to `-13` write the same bytes as v1.6.14-pre. One pinned core, the 19 files of Silesia and AIT A, B, C, E, F, G, H (AIT D left out); sizes are exact, the decode and encode costs are exact user-mode cycle counts (the encode cost on 8 files of Silesia).

| level | Silesia size | AIT size | decode cycles | encode cycles |
|---|---:|---:|---:|---:|
| `-1` | 28.77% -> **28.33%** | 46.70% -> 46.64% | +0.3% | +12% |
| `-8` | 25.55% -> **25.42%** | 45.52% -> 45.50% | -0.3% | +17% |

What moved: `-1` (greedy row parser) searches the 16 slots of its row instead of 8 and probes rep0, rep1 and rep2 as `-2` and `-4` do (2.6% fewer decode instructions per byte); `-8` takes 64-byte matches as sufficient instead of 48, and its 3-byte hash has 14 bits instead of 16. Per file at `-1`: nci -6.4%, xml -3.8%, reymont -2.7%, webster -2.0%, samba -1.9%, mozilla -1.6%, dickens -1.6%, ait_B -1.5%; at `-8`: nci -5.8%, xml -1.9%, webster -0.8%. **Larger than before:** only sao at `-1`, by 4.1 KB (+0.08%); none at `-8`. Files that decode more than 3% slower: ait_C +3.4% at `-1`, ooffice +4.8% at `-8`. Per file and level: `bakeoff/V1615_VS_V1614.md`. **Measured and not adopted:** at `-1` a 32-slot row (28.27% for +21% encode cycles; 28.12% with the rep probes for +28%), lazy matching (28.30%, sao +2.6%), 5- and 7-byte hashes (+0.1 and +0.27 points), 2^24 slots (-0.08 points for +60 MB); at `-8` 20 or 24 searches (25.28% and 25.23%, almost `-9`'s 25.19%) and a sufficient length of 96 or 128.

## Update 2026-10-23: v1.6.14-pre, levels -9 to -13 retuned

Encoder only: no format change and no decoder change; the fast tier and levels `-1` to `-8` write the same bytes as v1.6.13-pre. One pinned core, the 19 files of Silesia and AIT A, B, C, E, F, G, H (AIT D left out); sizes are exact, the decode and encode costs are exact user-mode cycle counts (the encode cost on 8 files of Silesia, because the top levels take half an hour per pass of the whole set).

| level | Silesia size | AIT size | decode cycles | encode cycles |
|---|---:|---:|---:|---:|
| `-9` | 25.33% -> **25.19%** | 45.51% -> 45.48% | -0.8% | +16% |
| `-10` | 25.09% -> **25.00%** | 45.48% -> 45.45% | -0.2% | +8% |
| `-11` | 25.01% -> **24.92%** | 45.40% -> 45.38% | -0.2% | +9% |
| `-12` | 24.99% -> **24.90%** | 45.37% -> 45.35% | -0.1% | +11% |
| `-13` | 24.98% -> **24.87%** | 45.36% -> 45.35% | -0.2% | +22% |

What moved: the tree takes matches of 64 (`-9`), 128 (`-10` to `-12`) and 256 bytes (`-13`) as sufficient instead of 48 and 64 (-0.07 points for +10% instructions, the cheapest gain), its 3-byte hash has 12 bits instead of 16 (-0.01 for nothing), `-10` searches 48 candidates instead of 64 (9% fewer instructions for 0.01 points). The refinement passes stay: a pass costs +95% instructions for 0.08 points but the text files (reymont, dickens, webster) keep gaining from them (without them they were 0.4-1% larger). Level `-8` is unchanged (the 12-bit hash made osdb 0.15% larger there); `-13` was retuned with `-12` because the new `-12` would have passed the old `-13`. **Larger than before:** only sao, by 4 to 18 bytes. Files that decode more than 3% slower: x-ray +4.6% at `-11`, +7.6% at `-12`, +3.3% at `-13`. Per file and level: `bakeoff/V1614_VS_V1613.md`. **Measured and not adopted:** pricing the optimal parse from the level `-5` parse (-0.03 points, but dickens +0.12% and reymont +0.25% larger), 5- and 6-byte tree hashes (+0.06 and +0.2 points), more than 48 searches (-0.003 to -0.007 points for +5% to +21%), inserting fewer positions (+0.10 points for -27% instructions), a fourth pass at `-13` (24.86% for +25% encode).

## Update 2026-10-22: v1.6.13-pre, levels -2 to -7 retuned

Encoder only: no format change and no decoder change; the fast tier, `-1` and `-8` to `-13` write the same bytes as v1.6.12-pre. One pinned core, the 19 files of Silesia and AIT A, B, C, E, F, G, H (AIT D left out); sizes are exact, the decode and encode costs are exact user-mode cycle counts (perf counters around the decode loop and the compress call, interleaved rounds, size-weighted), because lzbench's wall-clock speed moved by 10-20% between sessions while other jobs loaded the machine (load average up to 60).

| level | Silesia size | AIT size | decode cycles | encode cycles |
|---|---:|---:|---:|---:|
| `-2` | 28.09% -> **27.65%** | 46.32% -> 46.25% | -0.4% | +14% |
| `-3` | 27.45% -> **27.35%** | 46.21% -> 46.20% | -0.6% | +6% |
| `-4` | 27.32% -> **27.23%** | 46.20% -> 46.18% | -0.5% | +1% |
| `-5` | 27.21% -> **26.98%** | 46.13% -> 46.10% | -0.4% | +24% |
| `-6` | 26.90% -> **26.44%** | 45.86% -> 45.80% | -1.5% | +12% |
| `-7` | 26.60% -> **26.08%** | 45.66% -> 45.58% | -0.8% | +19% |

**Larger than before** (bytes, all within 0.11%): `-3` sao +733 B; `-4` x-ray +4,901 B (+0.104%), sao +618 B, ait_C +4 B; `-5` sao +3,218 B (+0.063%), mr +240 B, ait_G +1 B. Files that decode more than 3% slower than at the same level before: `-2` sao +5.4%, `-3` sao +4.2%, `-4` ait_H +3.1%, `-7` nci +3.9%. Per file and level: `bakeoff/V1613_VS_V1612.md`.

What moved: the row parser of `-2` and `-4` probes rep1/rep2 (charged 16 bits, otherwise the decode gets 1% slower), `-2` searches 16 candidates (was 8), `-3` 32 (was 24), `-5` follows 16 chain candidates (was 8), the optimal parser's tree of `-6` and `-7` searches 10 (was 8) with sufficient length 48 (was 32).

**Against the LZMA family at levels 2-5** (same machine, one thread, lzbench in memory, Silesia, 2026-10-22): xz -2/-3/-4/-5 26.88/26.38/24.70/23.67% at 12/8.6/5.1/3.7 MB/s; fast-lzma2 and uf-lzma2 -2/-3/-4/-5 26.59/25.46/24.57/24.12% at 17/11/9.3/7.9 MB/s (decode 80-120 MB/s); lzma (SDK) -2/-3/-4/-5 26.93/26.53/26.39/23.41% at 21/20/15/3.4 MB/s; zstd -3/-6/-9/-12 31.21/28.90/27.88/27.33% at 174/78/55/28 MB/s. Against lz6's own curve at the same encode speed (`-4` 27.23% at about 26 MB/s, `-5` 26.98% at about 12, `-6` 26.44% at about 7, `-7` 26.08% at about 5): xz -2 and lzma -2 are level with lz6, lzma -3/-4 and xz -3 are 1-2% smaller, xz -4/-5, fast-lzma2 and uf-lzma2 -3 to -5 are 5-9% smaller, and lz6 decodes about 10 times faster.

**Measured and not adopted:** an optimal parse over the row finder's candidates (a new strategy: Silesia 26.89% at 9.5 MB/s with 16 candidates, 26.61% at 8.7 with 32, 26.35% at 5.4 with the full search; it loses to level `-5` on osdb (+2.9%) and xml (+4.4%) and to the tree of `-6` on mozilla (+2%), and decodes up to 28% slower on some files); other gain weights for the lazy steps (none better); hash lengths 4, 6 and 7 at level `-2` (+1.8%, +0.2%, +1.1%); 64 chain candidates at `-5` (26.70% for +79% instructions); 32 (26.81% for +64% encode cycles instead of +24%).

## Update 2026-10-19: v1.6.12-pre against v1.6.11-pre, and against the LZMA family

The two sections below use the v1.6.12-pre level numbers (see [[Getting-Started]]); everything further down this page keeps the v1.6.11-pre numbers of its own session.

### v1.6.12-pre against v1.6.11-pre

One session, one pinned idle core (CPU 44), both versions built into one lzbench each and run interleaved (A/B/B/A, best of two passes); the 19 files of Silesia and AIT A, B, C, E, F, G, H (AIT D, the regenerated `random()` file, is left out); size-weighted over each corpus. Rows are the same engine rows: v1.6.12-pre's `-N` is v1.6.11-pre's `-(N+2)`, and `--fast=2` and `--fast=1` are v1.6.11-pre's `-1` and `-2`.

| row (v1.6.11-pre level) | Silesia size | enc MB/s | dec MB/s | AIT size | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|---:|---:|
| `--fast=2` (1) | 33.09% -> **32.56%** | 168 -> 133 | 1,029 -> 1,073 | 47.90% -> **47.70%** | 197 -> 159 | 1,107 -> 1,085 |
| `--fast=1` (2) | 31.58% -> **30.45%** | 142 -> 109 | 950 -> 986 | 47.52% -> **47.10%** | 167 -> 123 | 1,106 -> 1,077 |
| `-1` (3) | 28.79% -> **28.77%** | 63.4 -> 58.9 | 1,072 -> 1,070 | 46.70% -> 46.70% | 89 -> 83 | 1,109 -> 1,109 |
| `-3` (5) | 27.54% -> **27.45%** | 31.9 -> 29.3 | 1,106 -> 1,114 | 46.46% -> **46.21%** | 48.5 -> 36.7 | 1,022 -> 1,091 |
| `-6` (8) | 26.99% -> **26.90%** | 8.1 -> 7.7 | 1,010 -> 1,030 | 46.15% -> **45.86%** | 9.9 -> 9.3 | 947 -> 1,046 |
| `-10` (12) | 25.22% -> **25.09%** | 2.8 -> 2.6 | 1,096 -> 1,128 | 45.77% -> **45.48%** | 5.6 -> 5.3 | 1,004 -> 1,082 |
| `-13` (15) | 25.12% -> **24.98%** | 0.7 -> 0.7 | 1,109 -> 1,099 | 45.64% -> **45.36%** | 1.5 -> 1.5 | 989 -> 1,075 |

Sizes are exact. Single-file decode speeds move by up to 6% between passes of the same binary (mozilla at `-13`: -6.3% with identical bytes), so the reliable decode number is the exact cycle count (perf counters, best of 3 interleaved rounds, size-weighted): Silesia `--fast=2` -3.5%, `--fast=1` -3.4%, `-1` 0.0%, `-3` -0.2%, `-6` -0.2%, `-10` -0.7%; AIT -0.6%, -0.4%, -3.3%, -9.4%, -10.8%, -10.1%. Per file: `mr` -4% to -6% from level 2, `x-ray` -12% at `-10` and -21% at `-13`, AIT A -22% to -54%. A file whose compressed bytes did not change decodes with identical instructions (five that showed a one-off +2..+18% in the first pass were measured again, five rounds: -0.3% to +0.1%).

Encode is 21-24% slower on the two fast rows, 7-8% slower at `-1` and `-3`, 5-7% at `-6` and `-10`, the same at `-13`. **Larger than before** (bytes, all AIT): F +24 B at every row, G +98 B from `-1` up (+54 B at `--fast=2`, +507 B = +0.069% at `--fast=1`), A +153 / +151 B (+0.022%) at `--fast=2` / `-1`; slower to decode after a change of their parse: A +2.4% / +1.0% (`--fast=2` / `--fast=1`), H +1.6% (`--fast=1`), nci +1.3% (`--fast=1`), F +2.1% (`-13`). Every other file is the same size or smaller at every row (14 of 19 byte-identical from `-1` up). Exact sizes for the 19 files and 15 rows: `NEWS`, and the README of the release.

### Against the LZMA family, zpaq and RAR

Same machine, one thread on CPU 44, the 19 files, 2026-10-19. lz6 as of the renumbering but before the delta lanes (its Silesia size is the current 24.98%; in the session it was 25.12%, and its `-13` decode speed did not move beyond noise: 1,109 -> 1,099 in the table above). uf-lzma2 v1.6.3 sources, xz (liblzma LZMA2) `-9`, LZMA SDK 26.01 `-9`, fast-lzma2 `-10` (lzbench, in memory), zpaq 7.15 and zpaqfranz through their command lines (`-m5 -t1`, whole process, tmpfs, one round), RAR 7.23 (`-m5 -mt1`, whole process, three rounds, best per file; closed source, command line only, so its decode figure is not comparable with the in-memory ones).

| codec | Silesia | dec MB/s | AIT (7 files) | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -13** | **24.98%** | **1,118** | **45.36%** | **1,096** |
| xz -9 (LZMA2) | 23.02% | 115 | 45.92% | 57 |
| lzma -9 | 23.00% | 88 | 46.00% | 44 |
| fast-lzma2 -10 | 22.97% | 90 | 45.50% | 40 |
| uf-lzma2 -10 | 22.97% | 124 | 45.50% | 55 |
| uf-lzma2 -11 | 22.88% | 123 | 44.13% | 55 |
| RAR -m5 | 25.07% | 159 (process) | 48.62% | 71 (process) |
| zpaq -m5 / zpaqfranz -m5 | 18.45% | 0.35 | 40.79% | 0.36 |

lz6 `-13` decodes 9-13x faster than the LZMA family on Silesia (19-27x on AIT) at a size about 2 points (8-9%) larger. Gaps against xz -9 per file (Silesia, v1.6.12-pre): sao +15%, mozilla +15%, samba +12%, mr +12% (it was +19% before the delta lanes), xml +10%; lz6 is ahead on `ooffice` and AIT E and F, and on AIT as a whole against xz, lzma and RAR. RAR -m5 is level with `-13` on Silesia (RAR wins mr 27.78%, x-ray 49.10%, mozilla, ooffice, samba, xml and AIT H; lz6 wins dickens, nci, osdb, reymont, sao, webster and AIT A, B, C, E, F, G, per file against the sizes of the session) and 3 points behind on AIT. zpaq -m5 is 19-26% smaller than all the rest and about 3,000x slower to decode. Entry level: lz6 `-1` (28.77%) against `xz -1` (27.70%, 17 MB/s encode, 97 decode) and `lzma -1` (27.58%, 22/74): 4% bigger, about 3x the encode speed and 11-14x the decode speed. uf-lzma2 -10 and fast-lzma2 -10 write the same bytes; uf-lzma2 -11 searches lc/lp/pb per input (AIT 45.50% -> 44.13%).

## Update 2026-10-09: v1.6.11-pre (new decoder, tight extra-bit widths)

Re-measured in **one session**, one pinned core (`taskset -c 44`), load average below 3 all the time (sampled every 30 s): lz6 v1.6.11-pre at every level, lz6 v1.6.10-pre (commit 14228ba) at levels 1/3/8/15 and every competitor row below in the same window (zstd 1.5.7, lizard 2.1, lz5 v1.5, misa77 0.6.0, lz4 1.10.0, memlz 0.2 beta; the lzbench plugin still labels lz6 "1.6.9-pre"). An idle core boosts higher than the loaded ones of the sweep below, so **speeds in this update and in the 2026-10-01 tables are not comparable**; brotli, xz, zlib, fastlzma2, uf-lzma2 and lz6 HC were not re-run and stay in the old tables. The bytes: the decoder is the same for old streams (the format change shrinks the output by 0.2-0.3%); the decoder speed-up on the same compressed streams (v1.6.10-pre -> v1.6.11-pre, size-weighted) is x1.65, x1.69, x1.66, x1.65 on Silesia and x1.30, x1.36, x1.37, x1.38 on AIT at levels 1/3/8/15. What changed is in [[Decoder Internals]] and `NEWS`.

- **Against zstd (Silesia, one thread, same session).** lz6 now decodes faster than zstd at the same ratio from level 2 up and still encodes slower: lz6 -2 (31.58%) vs zstd -3 (31.21%): 1.11x the decode speed, 0.84x the encode speed; lz6 -3 (28.79%) vs zstd -6 (28.89%): 1.23x, 0.86x; lz6 -8 (26.99%) vs zstd -14 (27.03%): 1.19x, 0.71x; lz6 -12 (25.22%) vs zstd -17 (25.58%): 1.37x, 0.57x; lz6 -15 (25.12%) vs zstd -19 (24.96%): 1.40x decode, 3.8x slower to encode. zstd -1 (34.55%) still decodes 1.16x faster than lz6 -1 (33.09%).
- **Against lizard.** lizard -49 (28.62%) decodes 1.11x faster than lz6 -3 (28.79%) and encodes at 1.9 MB/s; lz6 -5 (27.54%) is 1.1 points smaller, decodes at 0.95x its speed and encodes at 33 MB/s.
- **Against misa77 / lz4:** unchanged in kind: memcpy-class decode (5.2 GB/s / 3.7 GB/s) at 42.65% / 47.60%.

### Silesia (212 MB, 12 files)

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| zstd 1.5.7 -19 | 52,891,946 | 24.96% | 2.8 | 807 |
| **lz6 v1.6.11-pre -15** | **53,235,107** | **25.12%** | 0.7 | **1,129** |
| **lz6 v1.6.11-pre -14** | **53,251,388** | **25.13%** | 1.0 | **1,131** |
| **lz6 v1.6.11-pre -13** | **53,294,747** | **25.15%** | 1.5 | **1,134** |
| lz6 v1.6.10-pre -15 | 53,416,718 | 25.20% | 0.7 | 684 |
| **lz6 v1.6.11-pre -12** | **53,449,473** | **25.22%** | 2.9 | **1,144** |
| **lz6 v1.6.11-pre -11** | **53,940,387** | **25.45%** | 3.9 | **1,095** |
| zstd 1.5.7 -17 | 54,207,531 | 25.58% | 5.1 | 837 |
| **lz6 v1.6.11-pre -10** | **54,404,878** | **25.67%** | 4.4 | **1,120** |
| **lz6 v1.6.11-pre -9** | **56,587,531** | **26.70%** | 6.2 | **1,069** |
| **lz6 v1.6.11-pre -8** | **57,208,934** | **26.99%** | 8.4 | **1,051** |
| zstd 1.5.7 -14 | 57,287,654 | 27.03% | 11.8 | 881 |
| lz6 v1.6.10-pre -8 | 57,390,652 | 27.08% | 8.3 | 633 |
| **lz6 v1.6.11-pre -7** | **57,854,555** | **27.30%** | 17.1 | **1,119** |
| zstd 1.5.7 -12 | 57,919,879 | 27.33% | 27.8 | 862 |
| **lz6 v1.6.11-pre -6** | **58,101,483** | **27.41%** | 28.9 | **1,148** |
| **lz6 v1.6.11-pre -5** | **58,365,582** | **27.54%** | 33.0 | **1,144** |
| zstd 1.5.7 -9 | 59,081,628 | 27.88% | 54.1 | 857 |
| **lz6 v1.6.11-pre -4** | **59,719,496** | **28.18%** | 49.3 | **1,098** |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.9 | 1,209 |
| **lz6 v1.6.11-pre -3** | **61,016,819** | **28.79%** | 65.1 | **1,092** |
| lz6 v1.6.10-pre -3 | 61,178,469 | 28.87% | 57.6 | 646 |
| zstd 1.5.7 -6 | 61,239,847 | 28.89% | 75.8 | 890 |
| zstd 1.5.7 -5 | 62,751,501 | 29.61% | 102 | 828 |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 2.2 | 793 |
| zstd 1.5.7 -3 | 66,137,723 | 31.21% | 171 | 874 |
| **lz6 v1.6.11-pre -2** | **66,927,072** | **31.58%** | 144 | **967** |
| **lz6 v1.6.11-pre -1** | **70,119,901** | **33.09%** | 170 | **1,043** |
| lz6 v1.6.10-pre -1 | 70,270,844 | 33.16% | 171 | 633 |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 360 | 1,207 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 328 | 1,235 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 52.0 | 5,205 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 555 | 3,663 |
| memlz 0.2 beta | 126,970,186 | 59.91% | 1,129 | 1,096 |

### AIT A-H (13 MB, 8 files)

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 v1.6.11-pre -15** | **5,082,521** | **38.69%** | 1.9 | **834** |
| **lz6 v1.6.11-pre -14** | **5,083,762** | **38.70%** | 2.5 | **835** |
| lz6 v1.6.10-pre -15 | 5,084,398 | 38.70% | 1.9 | 603 |
| **lz6 v1.6.11-pre -13** | **5,087,488** | **38.73%** | 3.6 | **837** |
| **lz6 v1.6.11-pre -12** | **5,097,479** | **38.80%** | 6.5 | **843** |
| **lz6 v1.6.11-pre -11** | **5,100,551** | **38.83%** | 8.6 | **843** |
| **lz6 v1.6.11-pre -10** | **5,102,307** | **38.84%** | 8.7 | **842** |
| **lz6 v1.6.11-pre -9** | **5,117,684** | **38.96%** | 9.5 | **836** |
| **lz6 v1.6.11-pre -8** | **5,138,904** | **39.12%** | 11.3 | **810** |
| lz6 v1.6.10-pre -8 | 5,140,591 | 39.13% | 11.4 | 593 |
| **lz6 v1.6.11-pre -6** | **5,173,103** | **39.38%** | 52.7 | **847** |
| **lz6 v1.6.11-pre -5** | **5,174,147** | **39.39%** | 55.0 | **846** |
| **lz6 v1.6.11-pre -7** | **5,176,112** | **39.40%** | 21.7 | **824** |
| **lz6 v1.6.11-pre -4** | **5,187,030** | **39.49%** | 62.7 | **842** |
| **lz6 v1.6.11-pre -3** | **5,200,902** | **39.59%** | 101 | **898** |
| lz6 v1.6.10-pre -3 | 5,204,721 | 39.62% | 104 | 661 |
| **lz6 v1.6.11-pre -2** | **5,292,359** | **40.29%** | 183 | **896** |
| **lz6 v1.6.11-pre -1** | **5,334,221** | **40.61%** | 216 | **898** |
| lz6 v1.6.10-pre -1 | 5,335,737 | 40.62% | 216 | 690 |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 5.7 | 1,097 |
| zstd 1.5.7 -17 | 7,388,815 | 56.25% | 8.3 | 1,104 |
| zstd 1.5.7 -14 | 7,531,904 | 57.34% | 15.2 | 1,037 |
| zstd 1.5.7 -12 | 7,552,509 | 57.49% | 38.3 | 1,033 |
| zstd 1.5.7 -9 | 7,578,176 | 57.69% | 69.8 | 1,036 |
| zstd 1.5.7 -6 | 7,611,083 | 57.94% | 98.0 | 1,037 |
| zstd 1.5.7 -5 | 7,619,521 | 58.00% | 129 | 1,000 |
| zstd 1.5.7 -3 | 7,695,386 | 58.58% | 196 | 1,084 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 445 | 1,383 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.8 | 1,560 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 2.1 | 1,013 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 457 | 1,943 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 52.7 | 7,955 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 791 | 5,156 |
| memlz 0.2 beta | 10,724,346 | 81.64% | 1,910 | 1,713 |

The sections below are the 2026-10-01 sweep (v1.6.9-pre) and keep its numbers and its conclusions (e.g. "the zstd ladder is ahead"), which the update above supersedes for decode speed.

## Silesia (2026-10-01 sweep, v1.6.9-pre)

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| uf-lzma2 1.2.0 -11 (asm decoder) | 48,483,163 | 22.88% | 1.2 | 118 |
| fastlzma2 1.0.1 -10 (C decoder) | 48,673,262 | 22.97% | 3.3 | 81.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 48,673,262 | 22.97% | 3.3 | 110 |
| zstd 1.5.7 -19 | 52,891,946 | 24.96% | 2.6 | 756 |
| **lz6 -15** | **53,416,718** | **25.20%** | 0.7 | **668** |
| **lz6 -13** | **53,479,947** | **25.23%** | 1.4 | **676** |
| **lz6 -12** | **53,636,281** | **25.31%** | 2.6 | **666** |
| zstd 1.5.7 -17 | 54,207,531 | 25.58% | 4.9 | 816 |
| **lz6 -10** | **54,594,576** | **25.76%** | 4.0 | **651** |
| zstd 1.5.7 -14 | 57,287,654 | 27.03% | 11.2 | 828 |
| **lz6 -8** | **57,390,652** | **27.08%** | 7.6 | **592** |
| zstd 1.5.7 -12 | 57,919,879 | 27.33% | 26.6 | 813 |
| **lz6 -7** | **58,046,491** | **27.39%** | 15.1 | **627** |
| **lz6 -6** | **58,272,166** | **27.49%** | 26.7 | **660** |
| **lz6 -5** | **58,534,476** | **27.62%** | 28.8 | **653** |
| zstd 1.5.7 -9 | 59,081,628 | 27.88% | 53.3 | 824 |
| **lz6 -4** | **59,879,274** | **28.25%** | 41.8 | **629** |
| zstd 1.5.7 -7 | 60,258,866 | 28.43% | 67.6 | 826 |
| lizard 2.1 -49 | 60,667,327 | 28.62% | 1.8 | 1,159 |
| zstd 1.5.7 -6 | 61,239,847 | 28.90% | 75.4 | 853 |
| **lz6 -3** | **61,401,238** | **28.97%** | 57.1 | **594** |
| zstd 1.5.7 -5 | 62,751,501 | 29.61% | 101 | 787 |
| zstd 1.5.7 -4 | 64,958,218 | 30.65% | 168 | 766 |
| lz5 v1.5 HC -15 | 65,595,195 | 30.95% | 2.0 | 769 |
| zstd 1.5.7 -3 | 66,137,723 | 31.21% | 170 | 850 |
| **lz6 -2** | **67,069,091** | **31.65%** | 135 | **536** |
| zstd 1.5.7 -2 | 69,332,724 | 32.71% | 252 | 949 |
| **lz6 -1** | **70,270,844** | **33.16%** | 164 | **620** |
| zstd 1.5.7 -1 | 73,229,468 | 34.55% | 348 | 1,166 |
| lizard 2.1 -30 | 85,765,250 | 40.47% | 318 | 1,197 |
| misa77 0.6.0 -1 | 90,385,225 | 42.65% | 51.2 | 4,933 |
| lz4 1.10.0 | 100,880,147 | 47.60% | 540 | 3,537 |
| memlz 0.2 beta | 126,970,186 | 59.91% | 963 | 888 |

The zstd -2, -3, -4, -6, -7, -9, -12, -14 and -17 rows and lz6 -6 come from a complementary run on 2026-10-02 (same machine, harness and pinning; the first sweep only had zstd -1, -5 and -19, which left the ladder between them out of the comparison). In that run lz6 -1/-2/-3 and zstd -1/-5 repeated within 4% of the rows above. The instruction counts behind the decode gap are in [bakeoff/SINGLE_THREAD_STUDY.md](https://github.com/YadeWira/lz6/blob/master/bakeoff/SINGLE_THREAD_STUDY.md).

## AIT A-H

| codec | size | ratio | enc MB/s | dec MB/s |
|---|---:|---:|---:|---:|
| **lz6 -15** | **5,084,398** | **38.70%** | 1.7 | **572** |
| **lz6 -13** | **5,089,348** | **38.74%** | 3.3 | **576** |
| **lz6 -8** | **5,140,591** | **39.13%** | 10.6 | **562** |
| **lz6 -3** | **5,219,589** | **39.73%** | 94.0 | **583** |
| **lz6 -2** | **5,294,924** | **40.31%** | 182 | **631** |
| **lz6 -1** | **5,335,737** | **40.62%** | 213 | **668** |
| uf-lzma2 1.2.0 -11 (asm decoder) | 6,914,570 | 52.64% | 2.2 | 64.8 |
| fastlzma2 1.0.1 -10 (C decoder) | 7,067,576 | 53.80% | 6.2 | 47.0 |
| uf-lzma2 1.1.0 -10 (asm decoder) | 7,067,576 | 53.80% | 6.2 | 63.9 |
| zstd 1.5.7 -19 | 7,351,946 | 55.97% | 4.7 | 1,049 |
| zstd 1.5.7 -1 | 7,869,981 | 59.91% | 431 | 1,352 |
| lizard 2.1 -49 | 8,041,060 | 61.21% | 5.3 | 1,518 |
| lz5 v1.5 HC -15 | 8,603,507 | 65.49% | 2.1 | 969 |
| lizard 2.1 -30 | 8,756,123 | 66.66% | 441 | 1,864 |
| misa77 0.6.0 -1 | 9,628,088 | 73.29% | 51.1 | 7,957 |
| lz4 1.10.0 | 9,938,605 | 75.66% | 774 | 5,148 |
| memlz 0.2 beta | 10,724,346 | 81.64% | 1,872 | 1,713 |

**Read AIT with care: one file decides it.** D is glibc `random()` output; lz6 regenerates it from its seed (2,000,000 → 7 bytes) and every other codec stores it raw. Without D:

| codec | without D | A | B | C | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **lz6 -15** | 45.66% | 55.27% | 18.45% | 27.04% | 79.45% | 79.44% | 29.22% | 38.72% |
| brotli -11 | 45.27% | 50.85% | 17.41% | 24.92% | 84.75% | 79.28% | 30.97% | 36.26% |
| uf-lzma2 -10 | 45.50% | 51.87% | 17.78% | 24.78% | 85.52% | 82.53% | 28.53% | 35.97% |
| xz -9 | 45.92% | 53.34% | 17.76% | 24.72% | 85.84% | 82.38% | 29.71% | 35.87% |
| zstd -19 | 48.06% | 51.77% | 18.06% | 26.66% | 88.52% | 87.83% | 31.61% | 38.49% |
| uf-lzma2 -11 | 44.13% | 51.87% | 17.78% | 24.59% | 78.01% | 79.12% | 28.51% | 35.86% |

lz6 has the best E among the codecs without a per-file parameter search (uf-lzma2 -11's lc/lp/pb search takes it: 78.01%); on F brotli -11 and uf-lzma2 -11 are slightly smaller (within 0.3 points); on A, B and C it still trails zstd -19, by 3.5/0.4/0.4 points (H, an x86 file, is now 0.2 points ahead) (6.0/1.2/2.2/2.5 before the entropy-priced parser). Without D lz6 -15 (45.66%) is ahead of xz -9 and zstd -19. Until 2026-09-22 these pages compared lz6's 7-file ratio (then 46.66%) with the other codecs' 8-file totals: a parser bug dropped D from lz6's denominator only (reported by uf-lzma2, fixed in `bakeoff/parse_lzbench.py`).

## Reading

- **Against LZMA2 (uf-lzma2, fastlzma2).** uf-lzma2 -11 has the best Silesia ratio in the table (22.88%), 2.6 points under lz6 -15, at ~110-118 MB/s decode; lz6 -15 decodes ~5.5x faster. uf-lzma2 and fastlzma2 produce byte-identical streams at levels 1-10; the uf-lzma2 rows use Igor Pavlov's assembler LZMA decoder (+36-48% decode over the C decoder in lzbench's fastlzma2 build).
- **Against lz4 / lz5**, the codecs lz6 replaces: lz6 -15 is 5.5 points smaller than lz5 HC -15 on Silesia and 22 points smaller than lz4.
- **Against zstd, on one thread, the zstd ladder is ahead over most of the range.** With every zstd level on the table: zstd -3 (31.21%) is smaller than lz6 -2 and -1 (31.65%, 33.16%), encodes as fast as lz6 -1 and decodes 1.3-1.5x faster; zstd -6 matches lz6 -3 (28.90% vs 28.97%) at 1.3x its encode speed and 1.4x its decode speed; zstd -12 is smaller than lz6 -5 and -6; zstd -14 matches lz6 -8; and lz6 -15 is 0.24 points behind zstd -19 (1.56 before v1.6.5-pre, 0.76 before v1.6.6-pre, 0.50 before v1.6.9-pre), 3.7x slower to encode and 1.13x slower to decode. (Earlier versions of this page compared only against zstd -1, -5 and -19, which made lz6 -1 and -3 look better than they are.) lz6 wins per file only where its transforms apply: ooffice (x86 filter: 38.18% vs 42.18% at the top, 41.27% vs 46.00% for lz6 -5 against zstd -12), x-ray (byte planes: 55.85% against 60.53% for zstd -19 and 62.68% for zstd -12); sao only at mid levels (71.18% for lz6 -5 against 71.69% for zstd -12; at the top lz6 -15 loses it, 69.90% against 68.95%). On the other files lz6 -5 is 0.3-1.7 points behind zstd -12 at a similar encode speed. Blocks are independent, so decoding also scales with `-T` (see Multithreaded CLI below).
- **Against brotli.** lz6 -15 decodes 1.5x faster than brotli -11, which is 1.7 points smaller.
- **Against lizard.** lz6 -15 is 3.4 points smaller on Silesia; lizard -49 decodes 1.7x faster.
- **Against misa77.** A different trade: memcpy-class decode (5-8 GB/s) with no entropy coding, and ~17 points worse ratio than lz6 -15 on Silesia.
- **memlz** is a compression-speed codec (~0.9 GB/s both ways on Silesia) with a worse ratio than lz4; it marks the fast end of the field.

## Multithreaded CLI (v1.6.10-pre)

A different measurement from the tables above: the **command line**, not the library in memory. `lz6 -N -B5 -T# -c silesia.tar` on Silesia.tar (212 MB as one file), wall time, best of 3, threads pinned to distinct physical cores of one socket (2x Xeon E5-2697A v4, shared machine, treat as +-10%). The compressed bytes are identical at every thread count.

| level | ratio | 1 thread | 2 | 4 | 8 | 16 | speed-up (16) | decode, 1 -> 16 threads |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 33.91% | 1.76 s | 1.28 | 0.78 | 0.77 | 0.76 | 2.3x | 445 -> 1,129 MB/s |
| 3 | 29.56% | 4.42 s | 2.51 | 1.71 | 1.43 | 1.23 | 3.6x | 445 -> 1,507 MB/s |
| 5 | 28.39% | 6.70 s | 3.89 | 2.67 | 1.89 | 1.74 | 3.9x | 468 -> 1,578 MB/s |
| 9 | 27.49% | 31.1 s | 17.5 | 10.9 | 7.69 | 6.16 | 5.0x | 458 -> 1,469 MB/s |

**v1.6.11-pre (2026-10-09, same method, CPU 0 vs CPUs 0-15 of a shared machine, one session with v1.6.10-pre for comparison):** decode 1 -> 16 threads -1 638 -> 1,230, -3 680 -> 1,260, -5 675 -> 1,222, -9 621 -> 1,180 MB/s (v1.6.10-pre in that session: 454 -> 1,050, 481 -> 1,061, 473 -> 1,094, 449 -> 1,126): +38-49% on one thread, +5-20% at 16, where the 0.16-0.19 s wall time is mostly fixed costs (reading the file, page faults on the output, the checksum) and other tenants. Compression: -9 31.8 -> 5.8 s (5.5x), -5 6.5 -> 1.75 s (3.7x), -3 4.15 -> 1.32 s (3.1x), -1 1.82 -> 0.74 s (2.5x); ratios 27.41 / 28.31 / 29.56 / 33.84%.

Level 1 is limited by the main thread (reading, segmentation, XXH32, copy: ~270 MB/s); the other levels by the number of blocks. The block size decides how many there are, and it is a ratio / speed trade-off. 8 threads, same file:

| block size | -3 ratio | -3, 1 -> 8 threads | -9 ratio | -9, 1 -> 8 threads | decode at 8 threads |
|---|---:|---:|---:|---:|---:|
| default (B7: segments up to 47 MB here) | 29.15% | 4.68 -> 1.82 s (2.6x) | 27.11% | 36.0 -> 15.0 s (2.4x) | 770-840 MB/s |
| `-B5` (16 MB) | 29.56% | 4.42 -> 1.43 s (3.1x) | 27.49% | 31.1 -> 7.69 s (4.0x) | 1,120-1,190 MB/s |
| `-B4` (4 MB) | 29.71% | 3.81 -> 1.22 s (3.1x) | 27.65% | 33.8 -> 6.01 s (5.6x) | 1,260-1,320 MB/s |

Smaller blocks cost 0.4-0.6 points here, and `-B4` is also faster on **one** thread (-3: 3.81 s vs 4.68 s to compress, 458 vs 394 MB/s to decode) because a block stays in cache. The default stays B7 for ratio (see the [[Architecture]] note on match windows). Rows within one table come from one run; across tables the one-thread times differ by up to 10% (other jobs on the machine). `--hc` and `-0` compress on one thread; decoding is multithreaded for every codec.

## Progress

Same harness, same machine. lz6 seq on Silesia:

| | v1.6.3-pre | v1.6.4-pre (decoder rewrite + seq v2) | v1.6.5-pre (priced parser, ladder, BMI2) | v1.6.6-pre (offset low bits, fast encode) | v1.6.7-pre (row hash, rich decode entries) | v1.6.8-pre (HUF 4X, fast1) | v1.6.9-pre (x86 filter, 32-slot rows) | v1.6.11-pre (decoder rewrite 2, tight extra bits)\* |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| level 15, ratio | 26.39% | 26.52% | 25.72% | 25.43% | 25.45% | 25.46% | 25.20% | **25.12%** |
| level 15, decode | 274 MB/s | 493 MB/s | 540 MB/s | 557 MB/s | 601 MB/s | 677 MB/s | 668 MB/s | **1,129 MB/s** |
| level 2, ratio | | 32.00% | 32.00% | 31.85% | 31.86% | 31.83% | 31.65% | **31.58%** |
| level 2, encode | | | 39.3 MB/s | 95.8 MB/s | 96.6 MB/s | 144 MB/s | 135 MB/s | **144 MB/s** |
| level 2, decode | 255 MB/s | 446 MB/s | 469 MB/s | 464 MB/s | 496 MB/s | 543 MB/s | 536 MB/s | **967 MB/s** |
| level 3, ratio | | | 32.00% | 31.73% | 29.14% | 29.16% | 28.97% | **28.79%** |

v1.6.10-pre did not change the engine (it adds `-T#` to the command line), so its one-thread numbers are those of v1.6.9-pre.

\* v1.6.11-pre column: measured on an idle pinned core (see the update at the top of this page), the other columns on a busier machine, so the speed figures of that column are not directly comparable with them; in the same idle session v1.6.10-pre decoded level 15 at 684 MB/s (x1.65 slower than v1.6.11-pre).

AIT is left out of this table: its v1.6.3-pre numbers were measured without file D (the parser bug above), so they are not comparable.

What changed is described in [[Decoder Internals]]. The remaining gap is structural, see [[Roadmap]].

## Multithreaded CLI: notes moved from the README

The decode column is whole-process wall time for 212 MB written to `/dev/null` (reading the file, page faults on the output, the content checksum), so it is below the in-process library numbers of the [Benchmarks](#benchmarks) section. With v1.6.10-pre in the same session it is 449 -> 1,126 (`-9`), 473 -> 1,094 (`-5`), 481 -> 1,061 (`-3`) and 454 -> 1,050 MB/s (`-1`): the faster decoder gives +38-49% on one thread and +5-20% on 16, where the 0.17 s wall time is mostly fixed costs and the other tenants of the machine.

Each thread works on one block, so the speed-up is bounded by the number of blocks and by the biggest one. On large inputs the seq levels default to `-B7` (blocks up to 256MB, chosen for ratio), which makes few, large blocks: on 8 threads the same file gains only 2.4-2.6x. `-B5` or `-B4` make more of them and cost 0.6-0.8 points of ratio (`-1`: 29.00% default, 29.56% `-B5`, 29.82% `-B4`) for 3-5.6x on 8 threads; `-B4` is also faster on a single thread. `--fast=2` is limited by the main thread (~270 MB/s).
