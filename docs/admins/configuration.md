# Configuration

All settings are in `plugins/Survivalmatica/config.yml`. Change it and run `/schematic reload`: switches, tiers,
bundles, printing, effects and recipes apply at once, and any setting that needs a restart is named. A broken
file changes nothing and says what is wrong; a typo under `features:` stops startup, so nothing is left on by
mistake.

## Sections

| Section | What it sets | More |
|---|---|---|
| `limits` | Hard limits for every schematic: size, volume, upload size and rate | |
| `printing` | Instant printing speed, a server-wide block budget, and where cranes may build | [Protection plugins](compatibility.md) |
| `tiers` | Per-rank limits | [Rank limits](rank-limits.md) |
| `bundles` | Ready-made permission sets | [Permissions](permissions.md#ready-made-bundles) |
| `features` | Every feature, on or off for everyone | [Permissions](permissions.md#feature-switches) |
| `crane-effects` | Crane sounds and visuals: `player`, `on` or `off` | |
| `upgrades` | Each upgrade's bonuses, and optional caps by rank | [Crane upgrades](../players/upgrades.md) |
| `recipes` | Every crafting recipe | [Crafting](../players/crafting.md) |
| `library` | The library folder | [Schematic library](library.md) |
| `capture` | The wand's item, and whether saving needs build access | |
| `denied-blocks` | Blocks that may never be printed, on top of the built-in list | |

## Recipes

Each recipe under `recipes:` has a `shape` of up to three rows and the `ingredients` its letters stand for.
Ingredients are item ids (`minecraft:paper`) or item tags (`#minecraft:logs`). Set `enabled: false` to turn a
recipe off. A mistake stops startup with a message naming it. Crafters (the redstone block) never make these
items.

## The default config

This is the complete default `config.yml`, with its comments.

```yaml
--8<-- "config.yml"
```
