# Saving schematics

A schematic is a saved copy of a build. There are three ways to get one.

## With the schematic wand

[Craft a Schematic Wand](crafting.md#schematic-wand), then:

- **Left-click** a block to set the first corner and **right-click** another for the second. You can point at a
  block up to 64 blocks away, so you can mark a roof from the ground.
- **Sneak, or point at the sky,** to mark the air block 4 blocks in front of you instead. This lets a corner
  float above a roof or beside a wall. While you sneak, a yellow outline shows which block you will mark.
- While you hold the wand, the marked area is drawn as a blue box only you can see.

![The wand's marked area](../images/wand-selection.jpg)

Then save it, either with a command or at a [drafting table](drafting-table.md#save-new-schematic):

```
/schematic save <name>
```

Names must be unique among your own schematics, ignoring case. `/schematic clear` forgets your corners.

The wand never breaks, places or opens anything. On servers with claims you can only save areas you could
build in, and container contents, book text and other hidden block data are never saved.

## From the server library

Your server may offer ready-made schematics. Open **Server library** at a drafting table and write one onto
paper like one of your own. See [Server library](drafting-table.md#server-library).

## With the client mod

The optional Fabric client mod lets you save schematics in single-player and upload them to the server. It is
never required; everything else on this wiki works with a vanilla client.

## How big can a schematic be?

Your rank sets the largest schematic you may save and build. By default that is 16 × 16 blocks across and up
to 128 high, and you may store 20 schematics. A crane's [Schematic size upgrade](upgrades.md) lets you save
bigger ones. `/schematic limits` shows your own numbers.
