# Special Level Graphics

Four one-player maps use pre-drawn special scenery instead of normal `Ground#` terrain-piece composition.

## Special files

`special0`–`special3` are ByteKiller-compressed.

After decompression every file is a valid Amiga IFF `FORM ILBM`.

All four share these properties:

| Property | Value |
|---|---|
| Width | 960 pixels |
| Height | 256 pixels |
| Bitplanes | 3 |
| Palette size | 8 colours |
| ILBM masking | 0 — no separate mask plane |
| BODY compression | 1 — ByteRun1 |

The files also contain `CMAP`, `CRNG`, `CAMG` and other normal IFF chunks.

## Mapping from level record

The special graphics selector is the 16-bit word at level-record offset `$001C`.

```text
0 = normal Ground# terrain
1 = special0
2 = special1
3 = special2
4 = special3
```

The four physical maps using these files are:

| Physical map | Special file | Physical-record title |
|---:|---|---|
| 1 | `special0` | `What an AWESOME level` |
| 2 | `special1` | `MENACING !!` |
| 4 | `special2` | `A BeastII of a level` |
| 11 | `special3` | `A Beast of a level` |

## Important level-record evidence

All four special physical records contain:

- **zero normal terrain placements**;
- **zero steel rectangles**;
- exactly **three placed objects**.

That proves their visible scenery is not assembled from the normal 400 terrain-placement slots.

The three placed objects provide the normal interactive features such as entrance and exit over the pre-drawn background.

## Bitmap and collision relationship

The special ILBMs have three image planes but **no separate IFF mask plane**.

Because the level records also contain no normal terrain pieces or steel rectangles, the special bitmap necessarily carries the shape information from which the playable scenery is derived, or that shape must be generated from it by the game.

Cross-format original Lemmings implementations use colour index 0 as empty space and non-zero special-image pixels as the solid terrain mask.

That rule reproduces the supplied special layouts correctly:

```text
special image index 0     = air
special image index 1–7   = visible/solid special terrain
```

The exact Amiga runtime routine which converts or tests those pixels has not yet been traced, so that final provenance check is retained on [[Further Investigation]].

## Coordinate relationship

The special picture itself is 960 pixels wide, whereas normal level coordinates use a 1600-pixel world.

The known special-level reconstruction places the 960-pixel picture within the wider level coordinate space rather than stretching it.

Placed entrance/exit object coordinates remain normal level coordinates and line up with the special scenery.

## Reconstruction sequence

A special level differs from a normal level primarily at the terrain stage:

```text
1. Decompress 2048-byte level record.
2. Read special selector at $001C.
3. ByteKiller-decompress special#.
4. Decode its ILBM / ByteRun1 image and palette.
5. Use the special bitmap as the pre-drawn scenery/terrain shape.
6. Place the normal Objects# objects from the level record over it.
7. Apply object trigger behaviour normally.
```

No `Ground#` terrain placements are present in the four supplied special maps.
