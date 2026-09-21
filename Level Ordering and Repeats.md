# Level Ordering and Repeats

The supplied archive contains **100 physical level records**, while the game presents **140 playable level slots**.

The difference is caused by deliberate one-player level reuse.

## Physical record numbering

Every decompressed `Level###` pack contains four records:

```text
physicalRecord = packNumber * 4 + slotWithinPack
```

For example:

```text
Level000 slot 0 = physical record 0
Level000 slot 3 = physical record 3
Level001 slot 0 = physical record 4
...
Level019 slot 3 = physical record 79
Level020 slot 0 = physical record 80
...
Level024 slot 3 = physical record 99
```

Physical records `0`–`79` are the one-player map set.

Physical records `80`–`99` are the 20 two-player levels and map in order to two-player levels 1–20.

## Why 80 one-player maps produce 120 campaign slots

The one-player campaign is:

```text
4 ratings × 30 levels = 120 campaign slots
```

Forty campaign slots deliberately reuse the geometry of one of the 80 physical one-player maps.

The repeated version keeps the physical map's:

- terrain placements;
- object placements;
- steel areas;
- graphics-set selection;
- initial screen-position field.

Its gameplay values and title can be replaced by data from `oddtable`.

## `oddtable`

`oddtable` is uncompressed and exactly **4480 bytes**:

```text
4480 = 80 × 56
```

It therefore contains one 56-byte alternative-property record for each of the 80 physical one-player maps.

Each record is:

| Offset | Size | Meaning |
|---:|---:|---|
| `$00` | 2 | Release rate |
| `$02` | 2 | Number of lemmings |
| `$04` | 2 | Number to rescue |
| `$06` | 2 | Time limit |
| `$08`–`$17` | 16 | Eight skill counts |
| `$18`–`$37` | 32 | Alternative title |

There are no terrain, object or steel placements in an `oddtable` record. It changes the properties of an existing physical layout rather than defining another map.

Example: `oddtable` record 6 contains the title:

```text
Not as complicated as it looks
```

and is used with the geometry of physical map 6 for its repeated campaign appearance.

## Retail campaign resolver

An independently documented retail ordering table represents a physical map as:

```text
fileNumber * 10 + partNumber
```

with a negative sign marking an `oddtable` property substitution.

Conversion to the physical numbering used by the supplied Amiga packs is:

```text
n = abs(orderValue)

externalFile = floor(n / 10)
part         = n % 10

physicalMap = externalFile * 8 + part
```

The Amiga storage location is then:

```text
Level pack = floor(physicalMap / 4)
pack slot  = physicalMap % 4
```

A positive campaign-order value uses the physical record's own header and title.

A negative campaign-order value uses the same physical map but substitutes the 24-byte gameplay block and 32-byte title from the corresponding `oddtable` record.

## Retail order arrays

The following signed arrays are the corroborating retail order values used by the resolver above. Each array has 30 entries.

### Fun

```text
91, 95, 96, 92, 93, 94, 97, -6, -12, -32,
-42, -7, 16, -17, -22, -24, -27, -43, -51, -63,
-84, 13, -41, -57, -60, -71, -46, -61, -65, -82
```

### Tricky

```text
0, -16, -21, -30, -31, -33, -34, -47, -62, -73,
-77, -80, -83, 2, -91, -93, -94, -95, -97, 3,
5, 6, 7, 10, 11, 12, 14, 15, 20, 17
```

### Taxing

```text
22, 23, 24, 25, 26, 27, 30, 31, 32, 33,
34, 35, 36, 37, 1, 40, 41, 42, 43, 44,
45, 46, 47, 50, 51, 52, 53, 54, 21, 67
```

### Mayhem

```text
55, 56, 57, 60, 61, 62, 63, 64, 65, 66,
-67, 70, 71, 72, 73, 74, 75, 76, 77, -92,
80, 4, 81, 82, 83, 84, 85, 86, 87, 90
```

These arrays are not claimed as a directly extracted Amiga table. They are a cross-format retail-order reference whose resolved physical maps, repeat substitutions and titles agree with the supplied Amiga level data.

## Confirmed sequence examples

The resolver produces the expected retail positions including:

| Campaign slot | Physical map | Title |
|---|---:|---|
| Fun 1 | 73 | `Just dig!` |
| Fun 2 | 77 | `Only floaters can survive this` |
| Fun 8 | 6, repeated | `Not as complicated as it looks` |
| Tricky 1 | 0 | `This should be a doddle!` |
| Tricky 14 | 2 | `MENACING !!` |
| Taxing 15 | 1 | `What an AWESOME level` |
| Mayhem 22 | 4 | `A BeastII of a level` |

The four special-background levels are therefore ordinary physical records in the same campaign resolver; their special graphics selection comes from the level header.

## Provenance

The physical packing and `oddtable` structure are directly observed in the supplied Amiga files.

The signed retail-order encoding above is cross-format corroboration from original Lemmings research data and produces the correct Amiga campaign/title sequence. The exact Amiga-native source table for that order has not yet been isolated in `Code`, `leveldata` or `main`; that provenance question is listed on [[Further Investigation]].
