# Data Inventory

The supplied archive contains the original game data used throughout this wiki. Mac `._*` metadata entries are ignored.

## Core level and graphics files

| Files | Count | Directly observed role |
|---|---:|---|
| `Level000`–`Level024` | 25 | ByteKiller-compressed level packs; each expands to four 2048-byte records |
| `Ground1`–`Ground5` | 5 | ByteKiller-compressed normal terrain bitmap streams |
| `Objects1`–`Objects5` | 5 | ByteKiller-compressed normal object/animation bitmap streams |
| `special0`–`special3` | 4 | ByteKiller-compressed special-level ILBM graphics |
| `oddtable` | 1 | 4480-byte uncompressed alternative gameplay/title table |
| `leveldata` | 1 | ByteKiller-compressed data block; 4756 → 9128 bytes |
| `Code` | 1 | ByteKiller-compressed program/code block; 67276 → 137042 bytes |
| `main` | 1 | 28686-byte program/data file; not wrapped in the same ByteKiller form |

The 25 compressed level packs occupy **71,028 bytes** in the supplied archive but expand to exactly:

```text
25 packs × 8192 bytes
= 204,800 bytes
= 100 physical levels × 2048 bytes
```

## Normal graphics streams

| File | Compressed bytes | Decompressed bytes | Graphics set |
|---|---:|---:|---|
| `Ground1` | 14,368 | 30,008 | Dirt |
| `Ground2` | 19,180 | 42,200 | Fire |
| `Ground3` | 13,088 | 30,400 | Marble |
| `Ground4` | 12,376 | 27,008 | Pillar |
| `Ground5` | 17,904 | 40,840 | Crystal |
| `Objects1` | 10,408 | 48,300 | Dirt |
| `Objects2` | 13,916 | 53,580 | Fire |
| `Objects3` | 9,296 | 47,740 | Marble |
| `Objects4` | 10,572 | 47,420 | Pillar |
| `Objects5` | 10,984 | 48,530 | Crystal |

The level record stores the normal graphics-set number as `0`–`4`. This maps to the filenames above by adding one:

```text
0 = Ground1 / Objects1 = Dirt
1 = Ground2 / Objects2 = Fire
2 = Ground3 / Objects3 = Marble
3 = Ground4 / Objects4 = Pillar
4 = Ground5 / Objects5 = Crystal
```

## Special graphics

| File | Compressed bytes | Decompressed bytes | Result |
|---|---:|---:|---|
| `special0` | 30,052 | 37,640 | valid `FORM ILBM` |
| `special1` | 18,980 | 26,058 | valid `FORM ILBM` |
| `special2` | 22,988 | 29,204 | valid `FORM ILBM` |
| `special3` | 34,696 | 41,588 | valid `FORM ILBM` |

All four special files contain 960×256, 3-plane ILBM images with ByteRun1-compressed BODY data.

## Raw IFF resources

There are **58 files** in the supplied archive which already begin with an IFF `FORM` header:

- **52 `8SVX`** sound/sample files;
- **5 `ILBM`** images;
- **1 `ANIM`** file.

The raw ILBM files include `dmalogo`, `endpic`, `rampic`, `Icons` and `Psygnosis`.

The 8SVX set includes resources such as `BasicFX`, `FullFX`, `piano`, `piano1`, `sax`, `strings2`, `elecguitar`, `elecbass`, `snare`, `clap` and `dogbark1`.

See [[Audio and Music Data]] for the distinction between proven sample formats and still-unidentified music sequence data.
