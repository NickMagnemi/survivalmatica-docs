# Getting started

This walks you through your first build, from saving a schematic to watching the crane finish it. Each step
links to a page with more detail.

!!! note "Permissions"
    What you can do depends on your rank. If a recipe gives nothing or a button is missing, your server has
    not given you that feature. `/schematic limits` shows what your rank allows.

## 1. Craft the tools

You need a [Schematic Crane](crafting.md#schematic-crane), a [Drafting Table](crafting.md#drafting-table) and,
to save your own builds, a [Schematic Wand](crafting.md#schematic-wand). All three are crafted; the recipes
show in your recipe book once you pick up one of their ingredients.

## 2. Save a schematic

Hold the wand, left-click one corner of a build and right-click the opposite corner. A blue box shows the
area you marked. Then run:

```
/schematic save my_house
```

You can also print schematics from your server's [library](drafting-table.md#server-library). See
[Saving schematics](saving.md).

## 3. Write it onto paper

Place the drafting table and right-click it. Open **My schematics**, pick your schematic and choose
**Write schematic**. It costs one paper and gives you a plan, the item a crane loads.

## 4. Place the crane

Place the crane facing where you want to build. The build starts 3 blocks in front of it. Right-click the
crane, choose **Load schematic** and pick your plan. A green outline and small ghost blocks show where the
build will go. To put it somewhere else, see [The build area](build-area.md).

## 5. Add materials

Put the materials in the crane's barrel, or in chests touching it. The crane's flag shows how it is doing:

| Flag | Meaning |
|---|---|
| Grey | No schematic loaded |
| Red | Materials are missing |
| Green | The crane has everything it needs |

A [material list](drafting-table.md#material-lists) from the drafting table tells you exactly what to
gather.

## 6. Start

Right-click the crane and choose **Start**. The crane swings each block over and lowers it into place. If it
runs out of something it waits and tells you; add more and it carries on. When it finishes, the plan goes back
into its barrel.

!!! tip "Clear the area first"
    Unless your rank lets the crane replace blocks, the whole build area has to be clear before it starts.
    Natural ground on the floor layer may stay. See [Blocks in the way](build-area.md#blocks-in-the-way).
