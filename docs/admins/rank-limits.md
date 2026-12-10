# Rank limits

Limits set how much each rank may build: how far, how big, how fast, and how many cranes. They come from
**tiers** under `tiers:` in `config.yml`.

Everyone gets the `default` tier. Give a rank another tier with its permission:

```
/lp group vip permission set survivalmatica.tier.vip true
```

A tier lists only what it changes; the rest comes from `default`. A player with several tiers gets the most
generous value of each. Being op grants no tiers. A crane uses its owner's limits, plus its
[upgrades](../players/upgrades.md).

```yaml
tiers:
  default:
    reach-sideways: 32
    max-cranes: 2
  vip:
    max-cranes: 5
    max-blueprint-size: 48
    ticks-per-block: 3
```

## Every limit

| Key | Default | Meaning |
|---|---|---|
| `reach-sideways` | 32 | How far a build may reach to each side of its crane, in blocks (at most 256) |
| `reach-up` | 96 | How far above the crane's base |
| `reach-down` | 32 | How far below |
| `max-cranes` | 2 | Cranes a player may own |
| `max-blueprints` | 20 | Schematics a player may store |
| `builds-per-day` | 0 | Builds a player may start in any 24 hours (`0` = no limit) |
| `build-cooldown-minutes` | 0 | Least time between starting two builds |
| `max-blueprint-size` | 16 | Largest width and length of a schematic to save, upload or build |
| `max-blueprint-height` | 128 | Largest height, limited separately so a small footprint can be tall |
| `max-blueprint-volume` | 2097152 | Most block positions (width × height × length) |
| `ticks-per-block` | 6 | Ticks between blocks for survival cranes (20 ticks = 1 second); lower is faster |
| `storage-containers` | 16 | Containers a crane uses besides its barrel (up to 64) |
| `storage-range` | 8 | How far away those may be, in blocks (up to 16) |
| `ghost-blocks` | 1500 | Ghost blocks shown in a build preview (`0` = none) |
| `paper-cost` | 1 | Paper used to write a schematic or material list (`0` = free) |

For `ticks-per-block` and `paper-cost` the most generous value is the smaller one. Sizes may not exceed
`limits.max-dimension` and `limits.max-volume`.

The default tier keeps new players to builds one chunk across, up to 128 high, placed anywhere within two
chunks of the crane.

A build counts against its owner the first time its schematic is started. Stopping and starting again, or
moving it, does not count again; loading a new schematic does. Players see their own limits with
`/schematic limits`.
