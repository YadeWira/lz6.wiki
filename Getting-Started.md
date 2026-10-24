# Getting Started

## Build

Linux / macOS (gcc or clang, C99):

```sh
make -C programs lz6
```

Windows, cross-compiled from Linux with mingw-w64 (static, Windows 7 SP1+), x64 and x86:

```sh
./build_windows.sh
```

> The seq codec sources (`lib/entropy/lz6fse.c`, `lz6seq.c`, `lz6huf.c`) are built at `-O2`. They miscompile at `-O3`; `programs/Makefile` handles this.

## CLI

```sh
lz6 -1 file              # compress with the seq engine (about the ratio of the LZMA family's first level, several times faster)
lz6 -13 file             # maximum compression
lz6 --fast file          # the seq engine's fast tier: speed over ratio (--fast=2 is faster still)
lz6 --hc -9 file         # classic LZ6-HC frame codec
lz6 -d file.lz6          # decompress (codec-agnostic, per-block dispatch)
lz6 -1 -c file | lz6 -d -c     # pipes
lz6 -m file1 file2       # multiple inputs
lz6 -3 -B5 -T0 file      # all cores: same bytes as one thread, several times faster on big files
lz6 -d -T4 file.lz6      # decompress on 4 threads (any file, any -T)
lz6 -b -13 file          # in-memory benchmark
```

- Levels `1`-`13` (14 and 15 mean 13 for now) and `--fast[=N]` select the **seq engine**: LZ match finder + FSE/rANS entropy stage. `--fast` is its fast tier (`--fast=1`, the default, or `--fast=2`: a larger N is faster). Before v1.6.12-pre the seq levels were 1-15 with 1 and 2 the fast tier: the old `-N` is `-(N-2)` now for N >= 3, and the old `-2` and `-1` are `--fast=1` and `--fast=2`.
- `--hc` with levels `1`-`15` selects the **classic HC frame codec**: byte-wise LZ, no entropy stage, very fast decode.
- Without a level, the fast LZ frame codec is used.
- `-B1`..`-B7` set the block size (64KB, 256KB, 1MB, 4MB, 16MB, 64MB, 256MB). Match windows go up to 32MB.
- `-T#` sets the worker threads (`0` = every core, default `1`). Compression is threaded for the seq levels (`1`-`13`, `--fast`; not `--hc`, `-0`); decompression for any file. The output does not depend on `-T`. Each thread works on one block, so a file only speeds up if it has several: the default block size of seq levels on large inputs is B7 (few, large blocks); `-B5` or `-B4` make more of them at a cost of 0.4-0.6 points of ratio, and `-B4` is also faster on a single thread. Memory grows with `-B` and `-T` (about two blocks per thread). Numbers in [[Benchmarks]].

## Levels

The seq engine (levels 1-13 and `--fast`) and the HC frame codec (`--hc`, levels 1-15) have separate level tables. The HC table is the frozen portable profile. The seq ladder is tuned to be strictly monotonic: every level compresses better and slower than the one before it.

| level | parser | Silesia | encode MB/s* |
|---:|---|---:|---:|
| `--fast=2` | single-pass fast, 2-way buckets (2^15 slots), 1 MB window, 2 positions indexed per match end | 32.56% | 133 |
| `--fast=1` | single-pass fast, 2-way buckets (2^19 slots), 4 MB window, rep1/rep2 probes, 3 indexed per match end | 30.45% | 109 |
| 1 | row hash, greedy, 16 candidates, rep1/rep2 probes | 28.33% | *53* |
| 2 | row hash, lazy, 16 candidates, rep1/rep2 probes | 27.65% | *36* |
| 3 | row hash, 32-slot rows, lazy 2, 32 candidates | 27.35% | *28* |
| 4 | row hash, 32-slot rows, lazy 2, 32 candidates, rep1/rep2 probes | 27.23% | *26* |
| 5 | lowest_price, 16 chain candidates | 26.98% | *12.5* |
| 6 | optimal, 10 searches, sufficient length 48 | 26.44% | *7.0* |
| 7 | optimal, 10 searches, sufficient length 48, full | 26.08% | *4.9* |
| 8 | optimal, 16 searches, sufficient length 64 | 25.42% | *3.8* |
| 9 | optimal, 32 searches, sufficient length 64 | 25.19% | *3.4* |
| 10 | optimal, 48 searches, sufficient length 128 | 25.00% | *2.4* |
| 11 | optimal, 64 searches, sufficient length 128, 1 refinement | 24.92% | *1.4* |
| 12 | optimal, 64 searches, sufficient length 128, 2 refinements | 24.90% | *0.89* |
| 13 | optimal, 64 searches, sufficient length 256, 3 refinements | 24.87% | *0.57* |

\* Silesia sizes: v1.6.15-pre, exact, all 15 rows (12 files, total of the compressed sizes over the total of the originals). Encode speed: lzbench, one thread, full Silesia, one pinned idle core (CPU 44), v1.6.12-pre measured in A/B/B/A with v1.6.11-pre on 2026-10-19 for the rows in plain type. The rows in *italics* are approximate: levels 8 and 9 are v1.6.11-pre's figures of 2026-10-09 (an upper bound: the rows measured again were 5-8% slower), and the levels retuned in v1.6.13-pre (2 to 7), v1.6.14-pre (9 to 13) and v1.6.15-pre (1 and 8) are the last measured MB/s divided by the exact encode cost measured on the new version (`+14%`, `+6%`, `+1%`, `+24%`, `+12%`, `+19%` for 2 to 7; `+16%`, `+8%`, `+9%`, `+11%`, `+22%` for 9 to 13; `+12%` and `+17%` for 1 and 8; the lzbench speeds of those sessions were too noisy to use, another job had the machine at a load of 60).

The fast tier uses a single-pass fast parser and levels 1-4 the row-hash match finder (see [[Architecture]]). The optimal levels (6-13) price every choice with the entropy costs the seq coder will actually charge. Those costs come from a cheap pre-parse; levels 11-13 then re-parse with refined prices.

## Library API (seq codec)

```c
#include "lib/entropy/lz6seq.h"

size_t LZ6_compress_seq(const char* src, size_t srcSize,
                        char* dst, size_t dstCap, int level);   /* 1..13 (14, 15 = 13); -1 = --fast=1, <= -2 = --fast=2; 0 = default (-7) */
size_t LZ6_decompress_seq(const char* src, size_t srcSize,
                          char* dst, size_t dstCap);            /* 0 on error */
```

`LZ6_decompress_seq` never writes outside `dst[0 .. original size)`, and it validates every length, offset and stream bound, so it is safe on corrupt input. Frames (`lib/lz6frame.h`) wrap seq, light-LZ and raw blocks with optional content checksums.
