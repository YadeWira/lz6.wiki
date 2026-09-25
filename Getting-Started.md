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
lz6 -2 file              # compress with the seq engine (good ratio/speed trade)
lz6 -15 file             # maximum compression
lz6 --hc -9 file         # classic LZ6-HC frame codec
lz6 -d file.lz6          # decompress (codec-agnostic, per-block dispatch)
lz6 -2 -c file | lz6 -d -c     # pipes
lz6 -m file1 file2       # multiple inputs
lz6 -b -15 file          # in-memory benchmark
```

- Levels `1`-`15` select the **seq engine**: LZ match finder + FSE/rANS entropy stage.
- `--hc` with levels `1`-`15` selects the **classic HC frame codec**: byte-wise LZ, no entropy stage, very fast decode.
- Without a level, the fast LZ frame codec is used.
- `-B1`..`-B7` set the block size (64KB, 256KB, 1MB, 4MB, 16MB, 64MB, 256MB). Match windows go up to 32MB.

## Levels

The seq engine (levels 1-15) and the HC frame codec (`--hc`) have separate level tables. The HC table is the frozen portable profile. The seq ladder is tuned to be strictly monotonic: every level compresses better and slower than the one before it.

| level | parser | Silesia | encode MB/s* |
|---:|---|---:|---:|
| 1 | fast | 33.43% | 95 |
| 2 | fast | 31.86% | 88 |
| 3 | price_fast | 30.71% | 67 |
| 4 | lowest_price, 1 candidate | 28.87% | 22 |
| 5 | lowest_price, 2 candidates | 28.32% | 21 |
| 6 | lowest_price, 4 candidates | 27.90% | 17 |
| 7 | lowest_price, 8 candidates | 27.60% | 14.7 |
| 8 | optimal, 8 searches | 27.31% | 7.1 |
| 9 | optimal, 8 searches, full | 27.03% | 5.0 |
| 10 | optimal, 16 searches | 26.00% | 3.6 |
| 11 | optimal, 32 searches | 25.79% | 3.3 |
| 12 | optimal, 64 searches | 25.55% | 2.7 |
| 13 | optimal, 64 + 1 refinement | 25.48% | 1.6 |
| 14 | optimal, 64 + 2 refinements | 25.45% | 1.1 |
| 15 | optimal, 64 + 3 refinements | 25.45% | 0.73 |

\* Single core, on a Silesia subset (dickens, samba, osdb, ooffice, xml), master after v1.6.6-pre (L3-L7 retuned 2026-09-25); L1-L6 and L7-L15 come from two runs on the same day. The Silesia column is the full corpus.

The optimal levels (8-15) price every choice with the entropy costs the seq coder will actually charge. Those costs come from a cheap level-3 pre-parse; levels 13-15 then re-parse with refined prices.

## Library API (seq codec)

```c
#include "lib/entropy/lz6seq.h"

size_t LZ6_compress_seq(const char* src, size_t srcSize,
                        char* dst, size_t dstCap, int level);   /* 1..15 */
size_t LZ6_decompress_seq(const char* src, size_t srcSize,
                          char* dst, size_t dstCap);            /* 0 on error */
```

`LZ6_decompress_seq` never writes outside `dst[0 .. original size)`, and it validates every length, offset and stream bound, so it is safe on corrupt input. Frames (`lib/lz6frame.h`) wrap seq, light-LZ and raw blocks with optional content checksums.
