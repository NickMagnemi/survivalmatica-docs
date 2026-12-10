# Permissions

Players get **no** Survivalmatica permissions by default. Give each rank a bundle, and take away single
features where you need to.

## The two built-in bundles

| Node | For | Notes |
|---|---|---|
| `survivalmatica.player` | Normal survival players | Crafting, saving, printing, every crane button |
| `survivalmatica.admin` | Admins (ops get it) | Everything in player, plus creative printing, replacing blocks, building outside claims, free items, managing others, the library, build records, rank tests and reload |

`survivalmatica.print.instant` (instant printing that still uses materials) is in no bundle, not even admin, so
ops in survival see the normal crane. Grant it on its own to the ranks that should have it.

## Ready-made bundles

More bundles live under `bundles:` in `config.yml`. Each becomes `survivalmatica.bundle.<name>`:

| Bundle | Grants |
|---|---|
| `bundle.visitor` | Printing from the server library and crafting a crane; no saving or uploading |
| `bundle.member` | The same as `survivalmatica.player` |
| `bundle.builder` | member, plus cranes replace blocks in the way |
| `bundle.vip` | builder, plus instant printing |
| `bundle.moderator` | builder, plus managing other players' cranes and the library |

```
/lp group default permission set survivalmatica.bundle.member true
/lp group vip permission set survivalmatica.bundle.vip true
```

Edit these or add your own, then run `/schematic reload`:

```yaml
bundles:
  vip:
    description: A builder who can also print instantly.
    permissions:
      - bundle.builder     # another bundle
      - print.instant      # a single feature
      - tier.vip           # a rank limits tier
      - -crane.rotate      # a leading "-" takes a feature away
```

List nodes without the `survivalmatica.` part. A typo, an unknown node, or a bundle that includes itself is
reported by name, and nothing changes. Bundles are false by default, so being op does not grant them.

## Feature switches

Every feature can be turned off for everyone under `features:` in `config.yml`, and given or taken away per
rank with its permission. A player can use a feature only when both allow it. A feature switched off in the
config is off for admins too, and its buttons are hidden.

To take one feature away from one rank, set its permission to false:

```
/lp group default permission set survivalmatica.crane.rotate false
```

| Feature | What it controls | Comes with |
|---|---|---|
| `upload` | Uploading from the client mod | player |
| `capture` | The schematic wand and `/schematic save` | player |
| `library.use` | Printing server library schematics | player |
| `print.creative` | Free instant printing in creative | admin |
| `print.instant` | Instant printing that still uses materials | granted on its own |
| `print.replace` | Cranes replace blocks in the way | admin |
| `print.clear-air` | Cranes clear blocks where the schematic has air | `print.replace` |
| `print.outside-claims` | Building outside claims | admin |
| `crane.storage` | The Open storage button | `print` |
| `crane.move` | Moving the build area | `print` |
| `crane.rotate` | Rotate 90° | `print` |
| `crane.mirror` | Mirror | `print` |
| `crane.inset-floor` | Setting the floor into the ground | `print` |
| `crane.mover` | Using the Surveyor's Rod | `print` |
| `crane.make-fit` | Make it fit | `print` |
| `crane.preview` | The build outline and ghost blocks | `print` |
| `crane.show-reach` | Show max reach | `print` |
| `crane.settings` | The Crane settings page | `print` |
| `crane.upgrades` | Installing crane upgrades | `print` |
| `table.place` | Placing a drafting table | `print` or `capture` |
| `table.write-plan` | Writing a schematic onto paper | `print` |
| `table.write-list` | Writing a material list | `print` |
| `table.load-crane` | Loading a crane from the table | `print` |
| `table.delete` | Deleting your own schematics | `print` or `capture` |
| `clipboard.check` | Checking a crane with a material list | `print` |
| `give.crane`, `give.table`, `give.wand`, `give.rod` | The free-item commands | admin |
| `craft.crane`, `craft.table`, `craft.wand`, `craft.rod`, `craft.upgrades` | The crafting recipes | player |

Placing and running a crane always needs `survivalmatica.print`. `manage.others`, `library.manage`,
`admin.builds`, `admin.testas` and `reload` are admin powers with no switch.

!!! tip "Old permission names"
    Every old `blueprintprinter.*` node still works and grants its `survivalmatica.*` twin.
