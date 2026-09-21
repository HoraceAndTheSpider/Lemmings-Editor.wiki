# Lemmings Amiga Data Reference

This wiki documents the structure of the supplied original **Amiga Lemmings** game data and the rules needed to reconstruct its levels from those files.

The supplied archive is the primary authority. External projects and historical format documentation are used only to corroborate structures or provide tables that have not yet been located in the Amiga program data itself.

## Current data model

The supplied data contains **25 `Level###` files**. Each ByteKiller-decompresses to exactly **8192 bytes**, which is four fixed **2048-byte level records**.

That gives:

- `Level000`–`Level019`: **80 physical one-player map records**;
- `Level020`–`Level024`: **20 physical two-player map records**;
- **100 physical map records** in total.

The one-player game presents **120 campaign slots**: Fun, Tricky, Taxing and Mayhem, 30 levels each. Forty of those slots reuse one of the 80 physical maps with different gameplay values and title text supplied through `oddtable`.

The complete original level set represented by the supplied files is therefore:

- **120 one-player campaign slots**;
- **20 two-player levels**;
- **140 playable level slots**;
- **100 physical 2048-byte map records**.

## Level construction at a glance

A normal level is assembled from three kinds of data:

1. a 2048-byte level record defines gameplay values and places terrain, objects and steel areas;
2. `Ground1`–`Ground5` provide the normal terrain-piece bitmap data;
3. `Objects1`–`Objects5` provide entrance, exit, hazard, trap, flag and decorative object graphics.

The four special levels replace normal terrain-piece composition with pre-drawn `special0`–`special3` ILBM graphics, while still using placed objects from the normal object sets.

## Wiki pages

- [[Data Inventory]]
- [[ByteKiller Compression]]
- [[Level Data Format]]
- [[Level Ordering and Repeats]]
- [[Graphics Sets and Reconstruction]]
- [[Objects Triggers and Collision]]
- [[Special Level Graphics]]
- [[Two Player Levels]]
- [[Audio and Music Data]]
- [[Further Investigation]]

## Evidence convention

Where possible, pages distinguish between:

- **directly observed Amiga data** — values and structures verified from the supplied files;
- **cross-format corroboration** — original Lemmings metadata from another platform which addresses or describes the supplied Amiga data correctly;
- **unresolved Amiga provenance** — behaviour which is reproducible and well corroborated, but whose exact table or routine has not yet been located in the supplied Amiga program data.

Unresolved items are collected on the single [[Further Investigation]] page rather than mixed into the main reference pages.

## External comparison sources

Useful corroborating references include:

- Exotica Lemmings information: https://www.exotica.org.uk/wiki/Lemmings
- modlem: https://github.com/sulix/modlem
- VorticonCmdr Lemmings research/source: https://github.com/VorticonCmdr/lemmings
- ByteKiller reference implementation: https://github.com/cyxx/another_js/blob/master/unpack.c
- Historical level-format discussion: https://groups.google.com/g/alt.lemmings/c/hvNa37Niz6A
- Lemmings Forums graphics discussion: https://www.lemmingsforums.net/index.php?topic=315.0
