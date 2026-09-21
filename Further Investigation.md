# Further Investigation

This is the single wiki page for unresolved format and runtime questions.

Confirmed findings should be moved to the relevant main page once the evidence is sufficient.

## Amiga-native normal graphics metadata

The supplied `Ground#` and `Objects#` pixel streams are decoded successfully using matching original Lemmings piece metadata, but the corresponding **Amiga-native table location** has not yet been isolated.

Required evidence:

- terrain piece dimensions and offsets in `Code`, `leveldata`, `main` or another supplied resource;
- object frame count, dimensions, frame stride and offsets;
- object trigger rectangles and trigger-effect values;
- animation control flags/timing;
- any table associated with the unexplained trailing object data.

## Amiga palette source

The normal-theme palettes currently match the reconstructed graphics closely, but the exact Amiga palette load path and original 12-bit colour words should be traced.

This should establish:

- where each normal graphics-set palette is stored;
- whether object and terrain palettes are loaded from one table or several;
- whether any runtime substitution occurs.

## Special-level collision routine

The four special levels contain no normal terrain placements or steel rectangles, and their ILBMs contain no separate mask plane.

Cross-format implementations derive solid terrain from the special bitmap with colour index 0 as air.

The remaining Amiga-specific proof is to locate the original routine which:

- converts the special bitmap into collision data; or
- directly tests special-image pixels for solidity.

## Object trigger runtime

The established object metadata explains trigger rectangles/effects and matches the supplied object graphics.

The Amiga code path should still be traced to establish the exact runtime handling of:

- exits;
- water;
- fire;
- traps;
- one-way fields;
- object-defined steel;
- trap reset/animation behaviour.

## Two-player runtime semantics

The 20 map records and their object structure are known.

Still to confirm from the Amiga program:

- how the common level-record lemming count is divided or carried into the two player populations;
- whether both players initially receive the same skill values from the single stored skill block;
- how independent release rates are initialised from the one stored release-rate word;
- how one shared entrance versus two entrances is assigned between players;
- how each exit is associated with the nearby coloured team flag;
- which player's score receives a lemming entering the opposite-colour exit;
- how saved lemmings carry forward between two-player rounds.

## Campaign order table provenance

The one-player retail order and repeat resolver are known and reproduce the correct campaign sequence.

The exact Amiga-native table containing or generating that order has not yet been located in `Code`, `leveldata` or `main`.

## `Objects#` trailing data

There is data in the decompressed object streams beyond the ranges currently described by the matching known object graphics tables.

Its purpose should be identified before the object-file format is considered completely documented.

## `leveldata`, `Code` and `main`

These resources should be investigated against concrete unresolved questions rather than by broad undirected disassembly.

Priority targets are:

1. graphics metadata and palette tables;
2. special-level collision generation;
3. object trigger handling;
4. one-player campaign ordering;
5. two-player runtime state.

## Music sequencing

The sample inventory is known, but the tune/sequence format remains unresolved.

Required work:

- decode the custom music data blocks;
- identify command/event structure;
- map referenced 8SVX samples/instruments;
- find the level-to-music selection table;
- correlate resulting tracks with reliable tune-name references such as Exotica.
