# The build area

The build area is where a crane will build its schematic. Choose **Build area »** in the crane menu to move,
turn and preview it.

![The Build area page](../images/menu-build-area.png)

## Seeing where it goes

After you load or move a schematic, a **green outline** shows the build area for 30 seconds. Inside it,
**ghost blocks** (small floating copies of each block still to place) show what the finished build will look
like. Only you see them. **Show build area** brings the preview back, and **Hide preview** takes it away.

![The build preview with ghost blocks](../images/build-preview.png)

**Show max reach** draws an orange fence around how far your crane can build, for 30 seconds.

## Moving it with sliders

**Move with sliders »** opens a page with three sliders: right and left, up and down, and forward and back, as
seen from behind the crane. Choose **Apply** to move the area; you stay on the page to adjust again.

![The sliders page](../images/menu-sliders.png)

Every part of a build must stay within your crane's reach. By default that is 32 blocks to each side, 96
above the crane's base and 32 below. A [Build area upgrade](upgrades.md) adds more. **Reset** puts the area
back in its default spot, 3 blocks in front of the crane.

## The Surveyor's Rod

The [Surveyor's Rod](crafting.md#surveyors-rod) moves the build area by pointing. Right-click your crane with
it to link it, then hold it:

| Action | Effect |
|---|---|
| Right-click a block | Centre the build on top of that block |
| Sneak-right-click a block | Set the build's floor into that block |
| Left-click | Push the area one block the way you are looking (look up or down to move it vertically) |
| Sneak-left-click | Pull the area one block back |
| Sneak and scroll | Rotate and mirror |

The rod never places or breaks anything, and only works within 128 blocks of a crane you control.

## Rotating and mirroring

**Rotate 90°** turns the build a quarter turn and **Mirror** flips it left to right. Stairs, logs, doors,
signs and other directional blocks turn with it, and so do the outline and the material counts.

## Make it fit

A schematic that does not fit where the crane has it still loads, with a warning, but will not start. **Make
it fit** turns it and, if needed, moves it back to the default spot so it fits, and tells you what it did.

Moving or turning the build area stops the crane, and the schematic starts over.

## Setting the floor into the ground

**Floor into ground** (or sneak-right-click a block with the rod) sets the build's floor into the ground: the
schematic's bottom layer takes the place of the top layer of ground. The crane swaps natural ground on that
layer (dirt, grass, stone, sand, gravel and similar) for the schematic's floor, and what comes out goes into its
barrel.

## Blocks in the way

Most ranks must **clear the build area** before a crane will start. Every spot in the outline must be empty
(grass, flowers, snow and water count as empty), already hold the right block, or be natural ground on the
floor layer when the floor is set into the ground. If something is in the way, starting tells you how many
blocks and where one of them is.

Some ranks let the crane **replace blocks in the way** instead. It then also clears spots the schematic
leaves empty, so the finished build matches exactly, and what comes out goes into its barrel. Either way the
crane never removes containers, doors, beds, unbreakable blocks or drafting tables.

!!! info "Claims"
    On servers with claims, a crane usually builds only inside your own claims. If part of the build is
    outside, the crane menu says which spot, and Make it fit moves the build inside.
