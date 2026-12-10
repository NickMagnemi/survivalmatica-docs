# Commands

The main command is `/schematic`. The old name, `/blueprint`, still works. Players only see the subcommands
they have permission for.

## For players

| Command | Permission | What it does |
|---|---|---|
| `/schematic save <name>` | `capture` | Saves the area between your two wand corners |
| `/schematic clear` | `capture` | Forgets your wand corners |
| `/schematic list` | print, capture or upload | Lists your schematics |
| `/schematic load <name>` | `print` | Loads a schematic you are carrying into the crane you are looking at |
| `/schematic start` / `stop` / `status` | `print` | Controls the crane you are looking at |
| `/schematic limits` | print, capture or upload | Shows your rank's limits and how much of them you use |

## For admins

| Command | Permission | What it does |
|---|---|---|
| `/schematic crane` | `give.crane` | Gives a free crane |
| `/schematic table` | `give.table` | Gives a free drafting table |
| `/schematic wand` | `give.wand` | Gives a free schematic wand |
| `/schematic rod` | `give.rod` | Gives a free Surveyor's Rod (`/schematic mover` also works) |
| `/schematic reload` | `reload` or `library.manage` | Re-reads `config.yml` and the library folder. Works from the console |
| `/schematic admin builds [player]` | `admin.builds` | Lists printed builds, newest first, with Teleport and Remove buttons |
| `/schematic admin cranes [player]` | `admin.builds` | Lists cranes with their owner and position |
| `/schematic admin tp build <id>` / `tp crane <id>` | `admin.builds` | Teleports you next to a build or crane |
| `/schematic admin here` | `admin.builds` | Says which build placed the block you are looking at |
| `/schematic admin remove <id> [confirm]` | `admin.builds` | Shows what would be removed; with `confirm`, removes the build |
| `/schematic testas <rank> [player] [time]` | `admin.testas` | Tries out another rank. See [Testing a rank](testing-a-rank.md) |
| `/schematic testas off [player]` | `admin.testas` | Ends a rank test early |

All permissions start with `survivalmatica.`, for example `survivalmatica.admin.builds`.

`/schematic reload` applies most settings at once and names any that need a restart. A broken `config.yml`
changes nothing and says what is wrong.
