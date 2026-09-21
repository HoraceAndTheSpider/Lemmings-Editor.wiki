# Objects Triggers and Collision

Visible artwork and gameplay collision are related but are not the same thing in Lemmings.

The useful distinction is:

```text
terrain pixels      = walkable / normally destructible ground
steel areas         = indestructible regions over terrain
object triggers     = exits, hazards, traps and directional restrictions
```

## Terrain solidity

For ordinary levels, terrain geometry comes from the composited `Ground#` pieces.

Opaque/non-transparent terrain pixels form the level's normal solid ground.

That ground is normally destructible by the appropriate skills:

- digger;
- basher;
- miner;
- bomber/explosion.

The terrain piece itself is not permanently categorised as "steel" or "dangerous".

The same visible terrain art can therefore behave differently depending on the level's steel and trigger data.

## Steel

Steel is explicitly stored in the 2048-byte level record as up to 32 rectangular areas.

These rectangles contain no artwork.

Their role is to mark overlapping terrain as indestructible. A steel rectangle does not need its own visible tile and should not be treated as a second terrain graphics layer.

See [[Level Data Format]] for the packed rectangle formula.

## Objects are separately placed

Entrances, exits, water, traps and other interactive features are object placements from the selected `Objects#` bank.

In the level record:

- object ID chooses the object type within the graphics set;
- X/Y chooses its location;
- flags control drawing behaviour.

The object's animation pixels are only the visible presentation.

Interactive objects also require metadata defining the active region relative to the object and the effect of entering it.

## Object trigger metadata

Matching original Lemmings object metadata contains fields for:

- animation flags;
- first animation frame;
- frame count;
- width and height;
- frame byte size;
- mask position;
- trigger left/top offset;
- trigger width/height;
- trigger effect;
- graphics offset;
- preview index;
- trap sound/effect information.

The bitmap offsets and dimensions correctly address the supplied Amiga `Objects#` streams.

The trigger fields therefore explain how a visually large object can have a smaller or differently positioned active area.

## Trigger effects

The established original Lemmings trigger-effect values used by the matching metadata include:

| Effect | Behaviour |
|---:|---|
| 1 | exit |
| 4 | trap |
| 5 | water / drowning |
| 6 | fire / lethal hazard |
| 7 | one-way restriction, one direction |
| 8 | one-way restriction, opposite direction |
| 9 | steel-type trigger region |

This is why, for example, blue water pixels are not intrinsically "water collision". The placed water object supplies both its animation and an associated drowning trigger region.

Likewise, an exit is a placed object with an exit trigger; the level's terrain pixels do not themselves encode "home".

## Entrance and exit IDs

Across the supplied normal and two-player levels:

- object ID `0` is used as the exit object;
- object ID `1` is used as the entrance hatch.

The graphics vary with the active theme because the IDs are interpreted within the selected `Objects#` bank.

## One-way areas

One-way behaviour is also object/trigger-driven rather than encoded by a unique terrain pixel colour.

The ground remains terrain, but directional digging/bashing/mining behaviour can be restricted while inside the one-way trigger region.

This is separate from steel: steel prevents destruction, while a one-way region restricts particular directions.

## Collision layers in practical terms

A reconstructed normal level therefore has several logically separate gameplay maps:

```text
visible terrain bitmap
    ↓
normal solid/destructible terrain

level steel rectangles
    ↓
indestructible portions of that terrain

object trigger rectangles
    ↓
exit / water / fire / trap / one-way effects
```

Keeping these concepts separate is necessary to reproduce the original gameplay semantics.

## Provenance note

Terrain placements and steel rectangles are directly present in the supplied Amiga level records.

Object animation pixels are directly present in the supplied Amiga `Objects#` streams.

The detailed object-trigger header interpretation is cross-format corroboration which addresses those Amiga object streams correctly. Locating the exact Amiga-native metadata table and runtime trigger routine remains a provenance task on [[Further Investigation]].
