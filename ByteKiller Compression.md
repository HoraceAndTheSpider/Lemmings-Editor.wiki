# ByteKiller Compression

Many of the important Amiga Lemmings resources use a reverse-stream LZ compression scheme commonly identified as **ByteKiller**.

It is used by the supplied level packs, normal graphics streams, special-level graphics and several program/data resources.

## Confirmed examples

| File | Compressed | Decompressed | Validation |
|---|---:|---:|---|
| `Level000` | 1,332 | 8,192 | four valid 2048-byte level records |
| `Ground1` | 14,368 | 30,008 | valid planar terrain-piece stream |
| `Objects1` | 10,408 | 48,300 | valid planar object/animation stream |
| `special0` | 30,052 | 37,640 | valid `FORM ILBM` |
| `leveldata` | 4,756 | 9,128 | valid decompression / zero CRC |
| `Code` | 67,276 | 137,042 | valid decompression / zero CRC |

All 25 `Level###` files independently decompress to exactly 8192 bytes.

## Trailer and stream direction

The decoder works backwards through the source.

The final three 32-bit big-endian values are used as:

```text
last long        = decompressed size
previous long    = CRC/check value
previous long    = initial bit-buffer
```

Additional 32-bit words are pulled backwards from the compressed stream whenever the bit-buffer is exhausted.

Output is also generated backwards, from the final byte of the decompressed buffer towards the first.

## Command families

The observed/reference decoder uses the following command forms:

- short literal copy;
- two-byte back-reference;
- three-byte back-reference;
- four-byte back-reference;
- variable-length back-reference;
- long literal copy.

The exact control-bit path used by the verified decoder is:

```text
0,0       short literal
0,1       2-byte reference
1,00      3-byte reference
1,01      4-byte reference
1,10      variable reference
1,11      long literal
```

The source words are XORed into the running CRC/check value. For every tested valid game resource the final CRC is **zero**.

That provides a useful independent test that a decompression has not merely produced plausible-looking output.

## Why structural validation matters

A successful decompressor was accepted only after the output also passed format-specific checks:

- every `Level###` output divides exactly into four valid 2048-byte records;
- all four `special#` outputs begin with valid IFF `FORM` / `ILBM` structures;
- normal graphics outputs decode into recognisable planar terrain and object art;
- the five `Ground#` lengths exactly match the final addressed terrain byte using the matching original piece metadata.

## Reference implementation

The compact implementation used for algorithm comparison is:

https://github.com/cyxx/another_js/blob/master/unpack.c
