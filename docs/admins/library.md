# Schematic library

The library is a set of schematics you provide for every player with `survivalmatica.library.use`. Players
open **Server library** at a drafting table and write one onto paper like their own.

## Adding schematics

Drop files into `plugins/Survivalmatica/library/` and run `/schematic reload` (the folder is also read at
startup). Supported files:

| Format | From |
|---|---|
| `.schem` | WorldEdit and Sponge schematics, versions 2 and 3 |
| `.litematic` | Litematica; all regions are merged into one |
| `.bpr` | Survivalmatica's own format |

A schematic is named after its file: `small_tower.litematic` becomes "small tower". Each file is checked with
the same size limits and block rules as player schematics; a file that fails is skipped, and the reason is
logged and shown to whoever reloaded.

Sign text and banner patterns are imported. Container items, other block data, entities and biomes are
ignored. Cranes and plans keep pointing at a library schematic across reloads as long as its file keeps its
name.

`/schematic reload` for the library needs `survivalmatica.reload` or `survivalmatica.library.manage`.

