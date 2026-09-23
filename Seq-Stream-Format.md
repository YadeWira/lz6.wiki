# Seq Stream Format

This is the byte layout of one block produced by `LZ6_compress_seq`, as read by `LZ6_decompress_seq` (`lib/entropy/lz6seq.c`). All multi-byte integers are little-endian unless marked otherwise. The format is a **lab format**: it changes between `-pre` versions (the last break was the repcode merge in v1.6.3-pre).

Notation:
- `vlq` is a 255-continuation integer: add bytes while the byte equals 255.
- An **rANS stream** is `[table][slen:4][x:4, big-endian][slen-4 bytes]`, where `x` is the initial decoder state.
- A **table** is `[L_bits:1][maxSym:1][3 bytes per symbol 0..maxSym: normalised frequency]`. Frequencies sum to `M = 2^L_bits`.

## Block header

```
[flags:1][isize:4]
```

| flags | meaning | payload |
|---|---|---|
| bit 3 set | byte-plane block | see *Plane blocks* below |
| bit 2 set | PRNG regeneration | `[seed:2]`. Output byte `i` = `glibc_random() >> (8 * (flags & 3))` |
| bit 0 set | stored | `isize` raw bytes |
| otherwise | normal seq block | the sections below, in order |

## 1. Literals

```
[lit_mode:1][lit_count:vlq] ...
```

| lit_mode | name | layout after `lit_count` |
|---:|---|---|
| 0 | raw | `lit_count` bytes |
| 1 | FSE order-0 | `[csize:vlq]` + rANS stream |
| 5 | Huffman | `[csize:vlq][k:1][256 code lengths][total_bits:4][MSB-first bitstream]`. Canonical codes, lengths ≤ 16, lookup table of `k ≤ 12` bits |
| 6 | FSE order-1, 16 contexts | `[csize:vlq][L_bits:1][16 × (L_bits:1 + 256×freq:2)][slen:4][x:4 BE][stream]`. Context = previous literal `>> 4` |
| 3 | FSE order-1, 256 contexts | `[csize:vlq][active bitmap:32][L_bits:1][fallback table][table per active context][slen:4][x:4 BE][stream]`. Context = previous literal; inactive contexts use the fallback table |

## 2. Sequence symbols

```
[sc:4]  [ll rANS stream] [ml rANS stream] [of rANS stream]
```

The three streams each carry `sc` symbols.

- **ll** (≤ 35): literal-length code. Value = `LL_base[c]` + `LL_extra[c]` extra bits.
- **ml** (≤ 36): `0` = *no match* (the last sequence carries only literals). Otherwise code `c-1` gives `ML_base[c-1]` + `ML_extra[c-1]` extra bits. Minimum match is 3.
- **of** (≤ 27): `0..24` = offset bucket `b` (offset in `[2^b, 2^(b+1))`). `25..27` = rep0 / rep1 / rep2.

The rep stack starts at `{0,0,0}`:
- A rep1/rep2 hit moves that entry to the front.
- A new offset different from rep0 is pushed onto the stack.

## 3. Offset residuals: per-bucket top-8 streams

This part is a list terminated by `[0][0:4]`:

```
[bucket:1][w:4][count:4][data]
```

- If `w` bit 31 is set, the bucket's symbols are stored raw (`count` bytes).
- Otherwise `w` is the size of an rANS stream (`maxSym` ≤ 255) carrying `count` symbols.

Each bucket's symbols are consumed in sequence order.

## 4. Offset low bits

```
[size:4][size bytes]
```

This is an LSB-first bitstream. A bucket `b ≥ 8` reads `b - 8` low bits:

```
offset = OF_base[b] + (top8 << max(b-8, 0)) + low
```

For `b < 8`, the top-8 symbol is the whole residual.

## 5. Extra bits

The rest of the block is an LSB-first bitstream. For each sequence it holds the ll extra bits, then the ml extra bits.

## Sequence semantics

For each sequence in order:
1. Copy `ll` literals.
2. If `ml == 0`, stop.
3. Otherwise copy `ml` bytes from `offset` bytes back. The copy may overlap, and the offset must be ≤ bytes produced so far.

There is no external dictionary: each block is self-contained.

## Plane blocks

```
[flags: 0x08 | s][isize:4]  then per lane: [mode:1][...]
```

- Stride is 4 if `(flags & 3) == 2`, else 2. `isize` is a multiple of the stride.
- Lane `j` holds bytes `j, j+stride, j+2·stride, ...`

| lane mode | payload |
|---:|---|
| 0 | raw: `isize/stride` bytes |
| 1 | `[csize:4]` + a normal seq block (header included) |
| 2 | `[csize:4]` + a Huffman stream (as literal mode 5, without `lit_count`) |
