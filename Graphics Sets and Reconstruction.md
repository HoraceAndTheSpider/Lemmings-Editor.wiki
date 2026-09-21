# Graphics Sets and Reconstruction

Normal Amiga Lemmings levels are not stored as complete level pictures.

The 2048-byte level record contains **placement instructions**. The actual terrain and object pixels come from the normal graphics banks selected by the level header.

## Five graphics sets

| Set | Theme | Terrain | Objects |
|---:|---|---|---|
| 0 | Dirt | `Ground1` | `Objects1` |
| 1 | Fire | `Ground2` | `Objects2` |
| 2 | Marble | `Ground3` | `Objects3` |
| 3 | Pillar | `Ground4` | `Objects4` |
| 4 | Crystal | `Ground5` | `Objects5` |

All ten files are ByteKiller-compressed.

## `Ground#` files

`Ground1`–`Ground5` contain the raw planar pixels for the terrain pieces.

The supplied files do not contain an obvious self-describing piece directory. Piece dimensions and offsets have therefore been compared with matching original Lemmings graphics metadata.

That comparison is unusually strong: for all five themes, the end of the final metadata-described 4-plane terrain piece is **exactly equal** to the decompressed Amiga `Ground#` stream length.

| Theme | Amiga stream bytes | Final metadata-addressed byte |
|---|---:|---:|
| Dirt | 30,008 | 30,008 |
| Fire | 42,200 | 42,200 |
| Marble | 30,400 | 30,400 |
| Pillar | 27,008 | 27,008 |
| Crystal | 40,840 | 40,840 |

The corresponding terrain-piece counts are:

| Theme | Pieces |
|---|---:|
| Dirt | 50 |
| Fire | 64 |
| Marble | 60 |
| Pillar | 62 |
| Crystal | 37 |

## Terrain pixel format

Terrain is decoded as **four 1-bit bitplanes**.

For a piece of width `w` and height `h`:

```text
bytes per plane = w * h / 8
bytes per piece = w * h / 2
```

The four plane bits combine to form a 4-bit colour index.

For normal terrain reconstruction, colour index 0 is transparent/empty and non-zero pixels contribute visible terrain.

## Terrain composition

Terrain records are applied in record order.

Each placement provides:

- terrain-piece ID;
- X/Y position;
- optional upside-down drawing;
- no-overwrite behaviour;
- erase behaviour.

This means the final map is a composited result, not merely a list of independent tiles.

The erase flag can remove pixels from terrain already drawn earlier in the record sequence. No-overwrite can restrict later drawing from replacing existing terrain.

## `Objects#` files

`Objects1`–`Objects5` contain the graphics for placed level objects, including:

- exits;
- entrance hatches;
- water/hazards;
- traps;
- one-way/team flags;
- decorative animated objects.

Object graphics are animated and use an explicit opacity mask.

For the recognised object-frame structure:

```text
4 image bitplanes
+ 1 one-bit mask plane
```

The separate mask matters because an object may contain visible colour-index-0/black pixels which must not automatically become transparent.

## Normal level reconstruction sequence

A normal level can be reconstructed from source data in this order:

```text
1. ByteKiller-decompress the required Level### pack.
2. Select one 2048-byte level record.
3. Read graphics set from offset $001A.
4. ByteKiller-decompress matching Ground# and Objects#.
5. Start with an empty 1600×160 playfield.
6. Apply terrain records in order using Ground# pieces and draw flags.
7. Apply placed object graphics using Objects# frames/masks and object flags.
8. Keep the level's steel rectangles separately for gameplay collision rules.
```

The resulting source-generated previews reproduce recognisable retail level layouts using the supplied Amiga bitmap data rather than pre-rendered screenshots.

## Metadata and palette provenance

The bitmap payloads are directly from the supplied Amiga files.

The current piece dimensions, offsets and normal 16-colour palette values are cross-checked against matching original Lemmings metadata from another platform because the Amiga-native metadata table has not yet been isolated.

The terrain extent equality above, successful object decoding and recognisable complete-level reconstruction provide strong evidence that those tables address the same underlying artwork.

The precise Amiga-native location of those tables and palette words remains on [[Further Investigation]].
