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

The seq engine and the HC codec share the match-finder table in `lib/lz6common.h`:

| levels | strategy | notes |
|---|---|---|
| 1-3 | `fast` | hash chains, few attempts |
| 4-5 | `price_fast` | cost-aware lazy parsing |
| 6-10 | `lowest_price` | deeper chains |
| 11-15 | `optimal_price_bt` | binary-tree finder + optimal (DP) parser |

Some levels are redundant on some corpora. For example, L6/L7 and L4/L5 are byte-identical on AIT, and L11-L15 span only 0.03 points. [[Benchmarks]] has the full curves.

## Library API (seq codec)

```c
#include "lib/entropy/lz6seq.h"

size_t LZ6_compress_seq(const char* src, size_t srcSize,
                        char* dst, size_t dstCap, int level);   /* 1..15 */
size_t LZ6_decompress_seq(const char* src, size_t srcSize,
                          char* dst, size_t dstCap);            /* 0 on error */
```

`LZ6_decompress_seq` never writes outside `dst[0 .. original size)`, and it validates every length, offset and stream bound, so it is safe on corrupt input. Frames (`lib/lz6frame.h`) wrap seq, light-LZ and raw blocks with optional content checksums.
