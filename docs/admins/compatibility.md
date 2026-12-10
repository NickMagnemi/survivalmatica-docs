# Protection plugins

Survivalmatica works with protection, logging and anti-cheat plugins through Minecraft's normal events, so it
needs none of them and depends on none of them.

## GriefPrevention

- Each block a crane places counts as placed by the crane's owner, so claim build trust applies. Blocks a claim
  refuses are skipped, reported, and refunded.
- A crane takes materials only from containers its owner has container trust in, checked every time.
- Saving with the wand needs build access to the area.
- The wand is recognised by a hidden tag, so it never clashes with GriefPrevention's golden shovel or stick.

### Keeping cranes inside claims

With GriefPrevention installed, `printing.build-in` in `config.yml` decides where cranes may build:

| Value | Cranes build |
|---|---|
| `own-claims` (default) | Only inside claims the crane's owner owns |
| `trusted-claims` | Inside claims where the owner has build trust |
| `anywhere` | Anywhere the owner may place blocks |

Every block of the build must be inside. This is checked before a build starts (the crane menu says which spot
is outside) and again for every block, so a claim that shrinks mid-build stops the crane at its edge. For these
cranes, **Show max reach** outlines only the parts of those claims within reach, and **Make it fit** moves the
build to the nearest spot inside them. `survivalmatica.print.outside-claims` (admin bundle) lifts the limit,
for example for builds at spawn.

## Logging plugins

Every block is placed through a real block-place event as the owner, and every block a crane removes through a
break event, so CoreProtect and similar plugins log them under the owner's name. To find and undo crane builds
specifically, see [Finding and removing builds](builds.md).

## GrimAC and other anti-cheats

Blocks are placed by the server, never inside a player's hitbox, so players are not set back or flagged as
stuck. The client mod only sends its own data channel and never fakes movement or placement.

## WorldGuard, Towny, Lands and others

They are covered by the same event-based checks.

## LuckPerms

Permissions are ordinary Bukkit permissions, so LuckPerms lists them and their children. See
[Permissions](permissions.md).
