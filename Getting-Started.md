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
lz6 -13 file             # high compression, fast decoding
lz6 -15 file             # maximum compression (v2.2.0; decodes at LZMA speed)
lz6 --fast file          # the seq engine's fast tier: speed over ratio (--fast=2 is faster still)
lz6 --hc -9 file         # hc v2 (v2.2.0): larger files than the seq engine, much faster decoding
lz6 --hc1 -9 file        # the classic HC codec (what --hc wrote until v2.1)
lz6 -d file.lz6          # decompress (codec-agnostic, per-block dispatch)
lz6 -1 -c file | lz6 -d -c     # pipes
lz6 -m file1 file2       # multiple inputs
lz6 -3 -B5 -T0 file      # all cores: same bytes as one thread, several times faster on big files
lz6 -d -T4 file.lz6      # decompress on 4 threads (any file, any -T)
lz6 -b -13 file          # in-memory benchmark
```

- Levels `1`-`15` and `--fast[=N]` select the **seq engine**: LZ match finder + FSE/rANS entropy stage. `14` and `15` (v2.2.0) write *adaptive blocks*, range-coded like LZMA: smaller, and about ten times slower to decode. Before v2.2.0 they meant 13. `--fast` is its fast tier (`--fast=1`, the default, or `--fast=2`: a larger N is faster). Before v1.6.12-pre the seq levels were 1-15 with 1 and 2 the fast tier: the old `-N` is `-(N-2)` now for N >= 3, and the old `-2` and `-1` are `--fast=1` and `--fast=2`.
- `--hc` with levels `1`-`15` selects **hc v2** since v2.2.0: byte-aligned LZ with no entropy stage, made for decoding speed, in blocks of at most 16 MB (`-B6` and `-B7` become `-B5`). `--hc` alone is level 1. Versions before 2.2.0 refuse these files with a header error.
- `--hc1` with levels `1`-`15` selects the **classic HC codec**, the one `--hc` selected until v2.1: same format, same bytes, and any version decodes it. Scripts that need the old format must use `--hc1`.
- Without a level, the fast LZ frame codec is used.
- `-B1`..`-B7` set the block size (64KB, 256KB, 1MB, 4MB, 16MB, 64MB, 256MB). Match windows go up to 32MB.
- `-T#` sets the worker threads (`0` = every core, default `1`). Compression is threaded for the seq levels (`1`-`15`, `--fast`) and `--hc` (not `--hc1`, `-0`); decompression for any file. Since v2.2.0 the command line starts fewer threads than asked when they would need more than half the physical memory (1.5 GB in a 32-bit build); `-v` says so. The output does not depend on `-T`. Each thread works on one block, so a file only speeds up if it has several: the default block size of seq levels on large inputs is B7 (few, large blocks); `-B5` or `-B4` make more of them at a cost of 0.4-0.6 points of ratio, and `-B4` is also faster on a single thread. Memory grows with `-B` and `-T` (about two blocks per thread). Numbers in [[Benchmarks]].

## Levels

The seq engine (levels 1-15 and `--fast`), hc v2 (`--hc`, levels 1-15) and the classic HC codec (`--hc1`, levels 1-15) have separate level tables. The classic HC table is the frozen [[Portable-Profile]]. The seq ladder is tuned to be strictly monotonic: every level compresses better and slower than the one before it.

| level | parser | Silesia | AIT (7 files) |
|---:|---|---:|---:|
| `--fast=2` | single-pass fast, 2^15 slots, 1 MB window, 2 positions indexed per match end | 31.79% | 47.29% |
| `--fast=1` | single-pass fast, 2^19 slots, 4 MB window, rep1/rep2 probes, 3 indexed per match end | 29.97% | 46.73% |
| 1 | row hash, greedy, 10 candidates, rep probes | 27.70% | 46.16% |
| 2 | row hash, greedy, 16 candidates, rep probes | 27.13% | 46.13% |
| 3 | row hash, lazy, 16 candidates, rep probes | 26.67% | 45.75% |
| 4 | row hash, 32-slot rows, lazy 2, 32 candidates | 26.40% | 45.70% |
| 5 | row hash, 32-slot rows, lazy 2, 32 candidates, rep probes | 26.25% | 45.68% |
| 6 | lowest_price, 18 chain candidates | 26.01% | 45.61% |
| 7 | optimal, 10 searches, sufficient length 48 | 25.41% | 45.22% |
| 8 | optimal, 20 searches, sufficient length 48 | 24.38% | 44.89% |
| 9 | optimal, 20 searches, sufficient length 64 | 24.25% | 44.87% |
| 10 | optimal, 32 searches, sufficient length 64 | 24.14% | 44.87% |
| 11 | optimal, 48 searches, sufficient length 128 | 23.96% | 44.85% |
| 12 | optimal, 64 searches, sufficient length 128, 1 refinement | 23.89% | 44.81% |
| 13 | optimal, 64 searches, sufficient length 128, 2 refinements | 23.86% | 44.80% |
| 14 | adaptive block (range coder): the smaller of its seq coding (optimal, 64 searches, 2 refinements) and an LZMA-style optimal parse (sufficient length 128, 48 cycles, context parameters chosen per block); a normal block stays unless the adaptive one saves 1/32; since 2.5 the seq coding runs only on lane-structured or barely compressible data | 22.56% | 43.50% |
| 15 | adaptive block: the smallest of the seq coding and an LZMA-style optimal parse (sufficient length 273, context parameters chosen per block) | 22.23% | 43.30% |

Sizes: v2.2.0, the library with one block per file, total of the compressed sizes over the total of the originals (Silesia: 12 files, 211,938,580 bytes; AIT: A, B, C, E, F, G, H, 11,136,308 bytes). Speeds are in [[Benchmarks]]. Levels 1-13 decode at about 1 GB/s; **14 and 15 decode at LZMA speed, around 90 MB/s**, and `-15` takes about 5 times as long as `-14` to compress Silesia.

The fast tier uses a single-pass fast parser and levels 1-5 the row-hash match finder (see [[Architecture]]). The optimal levels (7-15) price every choice with the entropy costs the seq coder will actually charge. Those costs come from a cheap pre-parse; levels 12-15 then re-parse with refined prices.

## hc v2 levels (`--hc`)

| level | Silesia | AIT (7 files) |
|---:|---:|---:|
| 1 | 52.16% | 76.00% |
| 2 | 46.99% | 71.22% |
| 3 | 44.24% | 69.44% |
| 4 | 38.03% | 65.35% |
| 6 | 35.10% | 62.46% |
| 9 | 33.60% | 60.85% |
| 12 | 31.25% | 59.44% |
| 13 | 30.23% | 59.19% |
| 15 | 29.48% | 58.68% |

Blocks of 16 MiB, v2.4.0. A compression context takes about 38-41 MiB at levels 1-7, 69-78 MiB at 8-12 and 174-182 MiB at 13-15, per thread.

## Library API

hc v2 has its own header, `lib/lz6hc2.h` (`LZ6_compress_hc2`, `LZ6_decompress_hc2`, `LZ6_createHC2`...; one context per thread). The classic codec is in `lib/lz6.h` and `lib/lz6hc.h`. The seq codec:

```c
#include "lib/entropy/lz6seq.h"

size_t LZ6_compress_seq(const char* src, size_t srcSize,
                        char* dst, size_t dstCap, int level);   /* 1..15; -1 = --fast=1, <= -2 = --fast=2; 0 = default (-7) */
size_t LZ6_decompress_seq(const char* src, size_t srcSize,
                          char* dst, size_t dstCap);            /* 0 on error */
```

`LZ6_decompress_seq` never writes outside `dst[0 .. original size)`, and it validates every length, offset and stream bound, so it is safe on corrupt input. Frames (`lib/lz6frame.h`) wrap seq, light-LZ and raw blocks with optional content checksums.
