# The crane

The crane is a barrel with a medieval treadwheel crane drawn above it: a braced timber tower with a ladder, a
deck with stone ballast, a treadwheel, an angled boom with a pulley, and a rope with a hook and pallet. Every
player sees it, with no mod or resource pack.

![A Schematic Crane](../images/crane.jpg)

## Placing a crane

[Craft a crane](crafting.md#schematic-crane) and place it facing where you want to build. By default the build
starts 3 blocks in front of the crane, centred on it and level with its base. Your rank sets how many cranes
you may own (2 by default).

The crane keeps a 2-block buffer around itself and its 5-block tower, so it never builds into itself.

## The crane menu

Right-click your crane to open its menu.

![The crane menu](../images/menu-crane.jpg)

| Button | What it does |
|---|---|
| **Load schematic** | Lists the plans you are carrying; pick one to load it |
| **Start** / **Stop** | Starts or pauses the build |
| **Take out schematic** | Stops the crane and gives the plan back |
| **Open storage** | Opens the crane's barrel |
| **Build area »** | Move, turn, mirror and preview the build. See [The build area](build-area.md) |
| **Upgrades »** | Install upgrades. See [Crane upgrades](upgrades.md) |
| **Crane settings »** | Turn this crane's sounds and visuals on or off |

The menu also shows what is loaded, the progress, and any missing materials. Sneak-right-click the crane to
open its barrel directly. Only you (and admins) get the menu; for anyone else the crane is just a barrel they
may or may not open.

## Materials

Put materials in the crane's barrel, or in chests, barrels or shulker boxes touching it. Storage can be
chained: a chest touching a connected chest is connected too, so a row or wall of chests works, and double
chests count in full. By default the crane uses up to 16 containers within 8 blocks, nearest first.

- On servers with claims you need container trust in each container.
- Furnaces, hoppers and other machines are never emptied.
- Renamed or enchanted items are never used up.

While a schematic is loaded, the crane checks its storage every two seconds. When the last missing item
arrives, its flag turns green, it sparkles, and you get a chat message. `/schematic status` shows what is
still missing.

Blocks that are already in the right place are left out of every material count, so a half-finished build
only asks for what is still missing.

## Building

Choose **Start** in the menu, or look at the crane and run `/schematic start`. In survival each block hangs on
the rope, swings over to its spot and is lowered into place. Your rank sets how fast (a block every 6 ticks by
default), and a [Speed upgrade](upgrades.md) makes it faster.

- If materials run out, the crane waits, tells you what it needs, and carries on when you add it.
- It never places a block inside a player or mob; it waits until they move.
- It only builds while you are online.
- Progress is saved, so it carries on after a server restart.
- When it finishes, it unloads the schematic and puts the plan in its barrel.

Some servers let certain ranks build instantly. Instant building still takes every item from the crane's
storage, unless an admin builds in creative.

## Crane settings

**Sounds** turns off the winch, creaking, placing sounds and chimes. **Visuals** hides the rope, the swinging
load and particles; blocks then simply appear at the same pace. The crane, its flag and the build preview
always show. Your server may have fixed these for everyone, in which case the buttons are hidden.

## Breaking a crane

Only you or an admin can break your crane, and explosions, pistons and fire cannot. Breaking it gives back a
crane item with its upgrades still installed, and drops the loaded plan.
