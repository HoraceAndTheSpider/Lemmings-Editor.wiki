# Level Data Format

Every physical level in the supplied Amiga data is a fixed **2048-byte record**.

Each decompressed `Level###` file contains four of these records concatenated back-to-back.

## Record layout

All multi-byte values in the record are **big-endian**.

| Offset | Size | Meaning |
|---:|---:|---|
| `$0000` | 2 | Release rate |
| `$0002` | 2 | Number of lemmings |
| `$0004` | 2 | Number to rescue |
| `$0006` | 2 | Time limit |
| `$0008` | 2 | Climbers |
| `$000A` | 2 | Floaters |
| `$000C` | 2 | Bombers |
| `$000E` | 2 | Blockers |
| `$0010` | 2 | Builders |
| `$0012` | 2 | Bashers |
| `$0014` | 2 | Miners |
| `$0016` | 2 | Diggers |
| `$0018` | 2 | Initial horizontal screen position |
| `$001A` | 2 | Normal graphics set, `0`–`4` |
| `$001C` | 2 | Special graphics set, `0` for normal or `1`–`4` |
| `$001E` | 2 | Special/Super-Lemming field |
| `$0020`–`$011F` | 256 | 32 object slots × 8 bytes |
| `$0120`–`$075F` | 1600 | 400 terrain slots × 4 bytes |
| `$0760`–`$07DF` | 128 | 32 steel slots × 4 bytes |
| `$07E0`–`$07FF` | 32 | Level title |

The first 32 bytes are therefore the gameplay/header section; the remaining 2016 bytes define the level construction and title.

## Gameplay header

The first 24 bytes contain the values visible to the player during play:

```text
release rate
number of lemmings
number to save
time limit
8 skill counts
```

The following words select the initial view and graphics resources.

The graphics-set mapping is:

| `$001A` | Theme | Files |
|---:|---|---|
| 0 | Dirt | `Ground1`, `Objects1` |
| 1 | Fire | `Ground2`, `Objects2` |
| 2 | Marble | `Ground3`, `Objects3` |
| 3 | Pillar | `Ground4`, `Objects4` |
| 4 | Crystal | `Ground5`, `Objects5` |

## Object records

There are 32 object slots at `$0020`.

Each is:

| Relative offset | Size | Meaning |
|---:|---:|---|
| `+0` | 2 | X position, stored with a +16 bias |
| `+2` | 2 | Y position |
| `+4` | 2 | Object ID |
| `+6` | 2 | Flags |

Decoded X is:

```text
x = storedX - 16
```

A flags word of zero marks an unused slot.

Confirmed draw flags include:

| Flag | Meaning |
|---:|---|
| `$0080` | upside down |
| `$4000` | only overwrite existing pixels |
| `$8000` | do not overwrite existing pixels |

Object ID is interpreted against the `Objects#` bank selected by the level's normal graphics-set word.

## Terrain records

There are 400 terrain slots beginning at `$0120`.

Each is one signed 32-bit value. `$FFFFFFFF` means unused.

The verified decode is:

```text
x = ((value >> 16) & $0FFF) - 16

yRaw = (value >> 7) & $01FF
y = yRaw - (yRaw > 256 ? 516 : 4)

terrainID = value & $003F
flags = (value >> 29) & $000F
```

The draw flags include:

| Flag bit | Meaning |
|---:|---|
| 0 | erase |
| 1 | upside down |
| 2 | no-overwrite |

The erase operation is suppressed when the no-overwrite flag is also set.

Terrain ID selects a piece from the active `Ground#` graphics stream.

## Steel records

There are 32 steel slots beginning at `$0760`.

Each four-byte record contains:

```text
position word
size byte
additional byte
```

For normal records:

```text
x      = (position & $01FF) * 4 - 16
y      = ((position >> 9) & $007F) * 4
width  = (size & $0F) * 4 + 4
height = ((size >> 4) & $0F) * 4 + 4
```

A zero position and zero size represent an unused slot. Records whose fourth byte is non-zero are not treated as normal steel rectangles by the established decoder.

Steel does not contain visible graphics. It marks existing terrain as indestructible for gameplay purposes.

## Title

The final 32 bytes at `$07E0` are the level title.

The field is fixed-width and does not require a separate string table for the physical level record.

## Whole-data validation

All **100 physical records** in `Level000`–`Level024` have been parsed using the structure above.

Across them:

- **14,892 terrain placements** were decoded;
- **1,235 object placements** were decoded;
- all normal graphics-set values are within `0`–`4`;
- all special graphics-set values are within the observed `0`–`4` range;
- no decoded terrain or object placement referred outside the corresponding known graphics tables.

This validates the record layout across the complete supplied level set rather than only against familiar example levels.
