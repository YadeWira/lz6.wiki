# Development

## Corpora

- **AIT A-H** (13.1MB, 8 files): the training set the project was tuned against. It is kept in `bakeoff/corpora/` and restored to `/tmp/ait_train` by `bakeoff/setup_competitors.sh`.
- **Silesia** (212MB, 12 files): external, never used for tuning. AIT alone flatters lz6, so both corpora are reported.

## The `bakeoff/` harness

| script | what it does |
|---|---|
| `bench_seq_speed.sh [--level N] [--asan] [--save F]` | seq round-trip + enc/dec MB/s on AIT, into exact-size buffers |
| `bench_seq_speed.sh --asan --fuzz N` | ASAN fuzz of corrupted raw seq streams |
| `bench_seq_speed.sh --asan --ffuzz N` | ASAN fuzz of corrupted frames through `LZ6F_decompress` |
| `bench_decode.sh` / `bench_encode.sh` | HC-codec decode/encode gates (round-trip, ASAN fuzz, byte-exact ratio vs `encode_baseline/`) |
| `run_vs_codecs.sh setup\|ait\|silesia` | lzbench head-to-head with lz6 + lz5 as plugins (`lzbench_lz6.patch`) |
| `parse_lzbench.py` | lzbench dumps → the tables in `VS_CODECS.md` |
| `mk_legacy_fixture.c` | rebuilds the LZ6S1 compatibility fixture |
| `seqgate.sh [REFTREE]` | the standing safety gate of the seq decoder (both clones, exact-size buffers, ASAN + UBSan, mutation fuzz, differential run against REFTREE, 32-bit build); `GATE_N=300000 TINY_N=5000` for a finished change; `XDIFF_EXT=1` for a backward-compatible format extension |

Other test programs live in `programs/`: `frametest`, `seqframetest` (seq frames, streaming, odd dst slices) and `lz6seq_test`.

## Rules for performance work

These rules come from `bakeoff/TASK.md` and past mistakes:

1. **Round-trip is a hard gate.** A faster wrong decoder is a failure.
2. **Safe on malformed input.** Never widen a copy that runs before its bounds check. Fuzz into **exact-size** output buffers, because over-allocated buffers (like the CLI's) hide out-of-bounds writes.
3. **Measure against the right baseline.** Build the baseline from `git archive master` and run base and candidate interleaved on a pinned core. This machine is shared: background load moves wall-clock numbers by ±5% and even cycle counts by ±3%. An early baseline in the decode work was taken while 24 compressions ran in the background and looked 2x slower than it was.
4. **Verify the consequence, not only the fix.** Check what else the change touches. Example: capping FSE precision is a decoder win, but it also changes the encoder's output, so ratio is re-measured on both corpora.
5. **Portable scalar path.** No SIMD-only code. Compiler builtins go behind `#if defined(__GNUC__)` with a fallback.
6. **Check the denominator.** Aggregates must use the real file sizes, not sizes rebuilt from a rounded ratio. A 0.00% ratio (lz6 on the PRNG file D) once dropped a whole file from one codec's totals and inflated its AIT lead for weeks. Check that every row of a table sums to the same original size.
7. **On a loaded machine count cycles, not seconds.** Another job at a load of 60 made lzbench's MB/s move by 10-20% between passes of the same binary; the perf-counter cycle counts around the decode loop and the compress call (`bakeoff/stdh.c`) moved by about 1%. Compare old and new interleaved, and rerun a pass whose load average was above 6.
8. **A same-bytes file that decodes a few percent slower in one pass is noise until proven otherwise.** Re-measure it with five interleaved rounds before reporting it: in the v1.6.12-pre check five such files (+2% to +18% cycles, identical instructions) were -0.3% to +0.1% the second time. lzbench's per-file speeds move by up to 6% between passes of the same binary; the exact cycle counts (perf counters, `bakeoff/stdh.c`) are the number to quote.
9. **Document dead ends.** `COMPETITORS.md` records the refuted hypotheses (order-1 gate, window cap, matched literals) so they are not retried blind.

## Format policy

Since v1.7.0 the compressed formats are frozen:
- Every stream that v1.6.11-pre or a later version writes decodes with every later version. A format *extension* that keeps every old stream valid (v1.6.12-pre's delta lanes were one) needs a line in `NEWS` ("FORMAT EXTENSION") and the specification (`lz6_Seq_format.md`) updated in the same commit; a break needs a new major version and a decoder shim for the old streams.
- The encoder must stay inside the format's limits (`lz6_Seq_format.md`, Limits): the gate's `limits` and `seqbig` stages run it past them on purpose.
- The seq level numbers are public API: v1.6.12-pre moved them (1-13 plus `--fast`), so a number in a doc or a script names a version.
- The classic HC codec (`--hc1`) stays byte-identical. hc v2 (`--hc`) has a frozen format since v2.2.0.
- Old LZ6S1 files keep decoding through a decode-only shim, verified against `bakeoff/compat_LZ6S1_C.lz6s1`.
- What the encoder writes for an input may change between versions, but not with the thread count or the address of the input: `bakeoff/gate/lowaddr.c` and the `-T` identity checks pin that.

## Windows

`./build_windows.sh` cross-compiles static x64/x86 binaries. Before claiming something works on Windows, verify on real Windows (Windows 7 SP1 x64 and Windows 10 VMs), not only by cross-compiling.

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request, on four jobs: Linux x86-64, Linux arm64, macOS arm64 and Linux x86-64 built with ASAN and UBSan. Each builds the command line (`make -C programs lz6`) and runs `.github/test.sh`:

- round trips of generated inputs (text, binary, 16-bit samples, zeros, noise, a repeat that crosses the 64 KB window, one byte, empty) at 23 option sets (`-0`, `--fast=1/2`, seven seq levels from `-1` to `-15`, `--hc1 -9`, five `--hc` levels, and combinations with `-B` and `-T`), decoded with one and with three threads, plus `-t`;
- the output at `-T4` equals the output of one thread;
- `bakeoff/clitest.sh` (100 checks, 93 on macOS; on Linux with the read-error injection). Its Silesia inputs are replaced by stand-ins made from the repo's sources, so no corpus is needed.

The Linux x86-64 job also runs `bakeoff/installtest.sh` (`make install` into a scratch directory, pkg-config, the four public headers against the shared and the static library). The compressed bytes are **not** compared between jobs: the format is frozen, the encoder's output is not (32-bit and 64-bit builds differ for some inputs). Windows is not in CI: it is tested on real Windows 7 SP1 and Windows 10 VMs (see below). The heavier checks (the mutation gate `bakeoff/seqgate.sh`, the libFuzzer harnesses, the corpus run) are run by hand before a release.

What the macOS job found when it was added (v1.7.0 + 4 commits): worker threads of `-T#` had the platform's default stack, 512 KB on macOS, and the seq encoder needs 512-768 KB, so `-T3` died with a bus error. The workers now reserve 8 MB (`MT_STACK_SIZE` in `programs/lz6mt.h`, pthread and Win32). Reproduce on Linux with `ulimit -s 512`. Also, `clitest.sh` checks the allocated size of a `--sparse` output only on Linux (APFS allocates differently).

## License

lz6 started as a fork of LZ5 v1.5, itself a LZ4 derivative, so the tree has three licenses, by origin:

| Part | License |
|---|---|
| lz6's own code: `lib/entropy/` (the seq engine), `programs/lz6mt.h`, `bakeoff/`, `.github/`, the format documents | MIT, Copyright (c) 2026 Yade Bravo (`LICENSE`; the files in `lib/entropy/` and `lz6mt.h` carry `SPDX-License-Identifier: MIT`) |
| `lib/` derived from LZ4/LZ5: `lz6.c`, `lz6hc.c`, `lz6frame.c`, `xxhash.c` | BSD 2-Clause, Copyright (c) Yann Collet and Przemyslaw Skibinski (`lib/LICENSE`) |
| `programs/` derived from the LZ4/LZ5 command line: `lz6cli.c`, `lz6io.c`, `bench.c`, `datagen*` | GPL v2 or later (`programs/COPYING`) |

The library is permissive (MIT and BSD). The `lz6` command-line program links the GPL-derived files, so the binary is GPL v2 or later; relicensing it as MIT would need the permission of its authors or a rewrite of the command line.

**For projects that embed lz6** (zpaq-std does): take the library files only. `lz6.c`, `lz6hc.c` and their headers are BSD-2: ship `lib/LICENSE` with them. The seq engine (`lib/entropy/`) is MIT: keep its notice. Copy nothing from `programs/`: GPL code would make the binaries GPL.

## How it is tested (v1.7.0)

How it is tested: the safety gate (`bakeoff/seqgate.sh`: ASAN and UBSan on the decoders, the encoder round trips, mutation fuzzing of both decoder variants against the previous release, the 32-bit build), five libFuzzer harnesses (`bakeoff/fuzz`), MemorySanitizer and ThreadSanitizer runs of the command line, 77 command-line checks (`bakeoff/clitest.sh`, including injected read errors), the streams of v1.6.11 to v1.6.15 (decoded three ways), aarch64 and armhf under qemu, i386 with and without SSE2, a round trip of a 39,778-file corpus of format samples, and Windows 7 SP1 and Windows 10 (win64 and win32, real VMs). Known limits: only little-endian hosts are tested; the "incompressible" shortcut of the seq encoder looks at the first 32 KB of a block; a library call has a setup cost of ~15 ms at levels 3 and up (it matters for tiny inputs).

## Tried for v1.7.1 and not adopted (2026-10-29)

The ratio and speed ideas looked at while v1.7.1 was a bug-fix release. None of them changed the code.

- **Fewer content cuts in the command line (LZ6S3).** Every cut makes independent blocks, so cross-cut matches are lost: on 54 large corpus files at `-1`, no cuts at all is 0.75% smaller in total (10 files better, 3 worse, per file from -38% to +6%), but on `silesia.tar` it is 5.5% **larger** (cuts at file boundaries give each file its own literal mode). A minimum segment of 64 MB: `silesia.tar -1` 60.65 MB -> 63.98 MB. A rule "cut only if the next window shares less than tau of its 8-byte strings with the segment": tau = 0.5 gives -0.59% on the 54 files and +0.65% on `silesia.tar`; the signal does not separate good cuts from bad ones (a cut with 9% in common cost 23% on `ind2impa.sc`: the loss is in data after the window). Test segmentation policies on tars and mixed archives, not only on single files.
- **Literal contexts from the match byte (the LZMA "matched literal").** Estimated by replaying the encoder's parse with adaptive counts: literals are 70-72% of the compressed size of `silesia.tar` at `-3` and `-8`; a context of the byte at the last offset on the first literal after a match saves 0.45-0.5% of the total, on every literal 1.7-2.4% (with a 4096-context table; the static tables of a real format would eat part of it), and some files get larger (`DannoISD`, `ind2impa`, executables). One file (`Ingame.egg`) gains 16%. Not worth a format change on average; a per-block optional literal mode is the form it could take.
- **Compression speed.** `-3`: 88% of the time is the row match finder (`LZ6HC_compress_row`; the candidate loop is ~60% of the instructions, ~290 instructions per byte); `-8`: 92% is the optimal parser. Entropy coding is under 5% at both. No single hot line; a faster finder means a different search and a different ratio, and the levels were tuned one by one in v1.6.12-v1.6.15.

## Measured for v2.0.0 (2026-11-06 .. 11-12)

What the format change was chosen from (Silesia, parse dumped from the encoder, static estimates):
- **Literals with a match-byte context** (what LZMA does): -0.1% to -0.6% of the output, and only on binaries (samba); on text it loses to the order-1 modes. Literals are 4-16% of the output on text (dickens, webster, xml): the sequences dominate, and half of the output is the offsets' raw bits.
- **Conditioning the sequence symbols** on each other (ml on ll, offset on ml, offset on the previous offset): 0.05-0.6% each. **Deeper repeat stacks:** 3 repcodes catch nearly all (32 add 3-4% of hits).
- **Per-chunk tables** (non-stationarity): -1% to -4% on xml, samba, ooffice: this is the gap to xz on structured data, and became the table epochs.
- Smaller epoch minimums (512 sequences, 4-8K literals) gave 0.01-0.03%; larger ones cost 0.2-0.5%. A midpoint-only split was worse and not faster.
- Epoch decode cost: a table rebuild per epoch (mozilla: 1,124 epochs, 12.8 M cycles of 197). A 512-bit charge per cut: 2 points of decode for 0.06% of size; 2 Kbit: 5.5% decode cost for 0.4% of size (not taken).
- Release flags matter: with -O3 -march=native the decode cost looked like 0-8%; with the release's -O2 generic build of lz6seq.c it is 7-13%, and inlining the table rebuild into the decode loop cost another 6% (it is out of line now).

## The v2.0.2 audit (2026-11-12)

A report from zpaq-std (a block stored whole because its first 32 KB were noise) led to an audit of every encoder decision taken from a prefix, a sample or the block's length, then to an adversarial review of the fixes. What it taught:
- **Reported and fixed:** the noise shortcut, the row parser's unbounded literal-run step, literal epochs dropped for lack of buffer room, the plane stride chosen from `srcSize % 4`, the plane "decisive" shortcut on UTF-16 text.
- **The review caught regressions in the first version of the fixes**, each against v2.0.1: a step cap of 256 made one corpus file 1.25% larger at -1 (1024 keeps it; non-monotonic: 64 and 512 were fine); "any soft window compresses the block" made gzip output 15-900 times slower for 0.2-0.5%; "fewer than 1 window in 64" stored a block of text followed by repeated noise that v2.0.1 compressed (entropy cannot see repeats); the stride test on entropies alone merged two channels with different distributions; the trial coded its sample at another stride than the block. Rule kept: a block v2.0.1 compressed must never be stored, so the first window decides as before and the rest of the block can only rescue a block.
- **Measured and left:** odd block lengths get no plane transform (format); the plane transform is all or nothing per block; the CLI segmentation cuts where a later part repeats an earlier one (+37% on text / binary / the same text); `seq_guard` and `bcj_detect` decide from a prefix (4-6% on niche inputs); a trial on 256 KB flatters the normal block by 3-5% at level 9.
- **Method that paid:** compare against the previous release on a broad file set per level (166 files, 1,432 pairs) with one change reverted at a time; and always time old and new interleaved in one session.

## hc v2 and the v2.2.0 tests (2026-12-16)

- `bakeoff/hc2vec/`: 110 hc v2 blocks for decoder writers (16 assembled by hand, 19 that a decoder must reject, 75 from the encoder). `verify.sh` decodes them with the library and with `jref.c`, a decoder written from the specification alone, and checks that the encoder still writes the same bytes.
- `bakeoff/hc2/hc2gate.sh`, run by `bakeoff/seqgate.sh`: crafted and mutated blocks against `jref`, frames, threads under TSan, 64-bit and 32-bit under ASAN and UBSan. New libFuzzer targets: `fz_hc2_dec`, `fz_hc2_rt`, `fz_hc2_diff`.
- `bakeoff/clitest/old/`: frames written by 1.7.1 and 2.1.0 that must still decode.
- `bakeoff/seqvec/` grew to 92 blocks, with adaptive blocks from lz6 and from liblzma.
- **Tuning hooks** (environment variables) are compiled only with `-DLZ6_TUNING`.
- **Before a release, run `bakeoff/installtest.sh` too.** CI runs it and the gate does not, and it fails on any compiler warning in the library.
- **Test scripts must not assume Linux tools.** macOS has no `taskset`, and the first CI run of v2.2.0 failed there for that reason. The vector scripts take `RUN=` (empty) to run without it.

## Test vectors and the encoder mask (v2.1.0, 2026-11-13)

- `bakeoff/seqvec/`: `mk.sh` rebuilds every vector deterministically from the test data paths (Silesia, AIT, audit2), `verify.sh WORK REFDIR` decodes them with the tree, the v2.0.0 and v1.7.1 libraries and zpaq-std's Python reference, `inspect.c` prints a block's tree (`-s`: one line, used by CI to check masks). `mkvec.c` assembles format 2 blocks by hand (37 built-in cases and a text description mode).
- **Binary files in this repository must be declared binary in `.gitattributes`**: the default rule is `* text eol=lf`, and git silently rewrote CR LF in 42 of the 80 vectors at the first commit. CI now compares every vector with the SHA-256 of `MANIFEST.tsv`, which caught it.
- `LZ6_compress_seq_opt`: the restriction travels as a `const seq_opt_t*` through the encoder (no global state). The default path is checked byte for byte against the previous release (2,189 pairs); the masks were fuzzed (4,800 random, 16,384 exhaustive, 2,000 final cases under ASAN/UBSan, a TSan run with 8 threads). A mode that can be masked out must not be the only thing that kept another mode within its limits: removing mode 7 left mode 5's single stream with a 32-bit bit count for 640 MB of literals.
