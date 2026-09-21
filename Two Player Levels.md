# Two Player Levels

The Amiga two-player levels use the **same 2048-byte physical level-record format** as the one-player maps.

They are not stored in a second map format.

## Storage

The final five level packs contain all 20 two-player maps:

```text
Level020 = two-player levels 1–4
Level021 = two-player levels 5–8
Level022 = two-player levels 9–12
Level023 = two-player levels 13–16
Level024 = two-player levels 17–20
```

Equivalently:

```text
twoPlayerLevel = physicalRecord - 79
```

for physical records `80`–`99`.

The supplied physical order maps directly to two-player levels 1–20.

## Same record fields

Every two-player record still contains the normal fields at the normal offsets:

- release rate;
- lemming count;
- rescue value;
- time limit;
- eight skill counts;
- initial screen position;
- normal graphics set;
- object placements;
- terrain placements;
- steel rectangles;
- title.

There is no second copy of these fields for Player 2 inside the 2048-byte map record.

Separate per-player runtime state is therefore a game-mode behaviour rather than a second block of level-file fields.

## Graphics

All 20 supplied two-player records:

- use one of the five normal graphics sets;
- have special graphics selector `0`;
- use no `special#` background.

They therefore reconstruct from the same `Ground1`–`Ground5` and `Objects1`–`Objects5` resources as normal one-player stages.

## Entrances and exits

Every supplied two-player level contains exactly **two exit objects** using object ID `0`.

Entrance count varies:

- **9 levels** contain one entrance object;
- **11 levels** contain two entrance objects.

The entrance is the normal object ID `1`.

This shows that the two-player format does not require one physical hatch per player: some maps deliberately use a shared entrance.

## Team flags

The two exits are visually distinguished by separately placed animated flag objects.

Every supplied two-player level contains:

- one object ID `2`;
- one second style-dependent flag object.

The observed pairing is:

| Graphics set | Theme | First flag ID | Second flag ID |
|---:|---|---:|---:|
| 0 | Dirt | 2 | 9 |
| 1 | Fire | 2 | 9 |
| 2 | Marble | 2 | 7 |
| 3 | Pillar | 2 | 7 |
| 4 | Crystal | 2 | 3 |

For the Dirt set, direct frame extraction shows IDs `2` and `9` as the green and blue team flags.

The flag is a separate placed object from the exit itself. The exit remains object ID `0`.

## Two-player physical level list

| 2P level | Physical | Source | Theme | Title |
|---:|---:|---|---|---|
| 1 | 80 | `Level020` slot 0 | Dirt | `There can be only one` |
| 2 | 81 | `Level020` slot 1 | Dirt | `We're in this one together` |
| 3 | 82 | `Level020` slot 2 | Crystal | `Still everything to play for` |
| 4 | 83 | `Level020` slot 3 | Fire | `May the craftiest player win` |
| 5 | 84 | `Level021` slot 0 | Pillar | `and the winner is.....` |
| 6 | 85 | `Level021` slot 1 | Marble | `In the thick of the fray` |
| 7 | 86 | `Level021` slot 2 | Pillar | `Just for fun or to the death?` |
| 8 | 87 | `Level021` slot 3 | Fire | `Game on! Choose your tactics.` |
| 9 | 88 | `Level022` slot 0 | Pillar | `The Passing Place` |
| 10 | 89 | `Level022` slot 1 | Fire | `Take what you can, when you can` |
| 11 | 90 | `Level022` slot 2 | Crystal | `Any chance of a truce?` |
| 12 | 91 | `Level022` slot 3 | Dirt | `Good game! Good game!` |
| 13 | 92 | `Level023` slot 0 | Dirt | `The Hammock...` |
| 14 | 93 | `Level023` slot 1 | Crystal | `The Pipe Room...` |
| 15 | 94 | `Level023` slot 2 | Fire | `Graffiti` |
| 16 | 95 | `Level023` slot 3 | Dirt | `The Rubbish Dump` |
| 17 | 96 | `Level024` slot 0 | Crystal | `The Crystal Cavern Mark II` |
| 18 | 97 | `Level024` slot 1 | Pillar | `The Rope Bridge` |
| 19 | 98 | `Level024` slot 2 | Dirt | `Islands in the Sky` |
| 20 | 99 | `Level024` slot 3 | Pillar | `Cross-over Point` |

Whitespace padding in the fixed 32-byte title field has been trimmed in this table.

## What is not encoded twice

The map record does **not** contain:

- a separate Player 1 skill block;
- a separate Player 2 skill block;
- two release-rate words;
- explicit "Player 1 exit" and "Player 2 exit" record types.

Those distinctions must be established by the two-player game mode and object relationships at runtime.

The exact Amiga runtime rules for team ownership, saved-lemming carry-over and the relationship between coloured flag objects and exit ownership are listed for code-level confirmation on [[Further Investigation]].
