# Upgrading from Blueprint Printer

Survivalmatica is the same plugin as Blueprint Printer under a new name, and blueprints are now called
schematics. Replace the old jar with the new one and restart; nothing else is needed.

- **Remove the old jar.** Delete the old plugin jar from `plugins/`, or the plugin loads twice.
- **Data:** on first start, `plugins/BlueprintPrinter/` is moved to `plugins/Survivalmatica/`, so cranes, saved
  schematics, build records and `config.yml` carry over. If both folders exist, the new one is used and the old
  one is left for you to sort out.
- **Command:** `/schematic` is the main command; `/blueprint` still works.
- **Permissions:** nodes are now `survivalmatica.*`. Every old `blueprintprinter.*` node still exists and grants
  its new twin, so LuckPerms groups set up with the old names keep working, including nodes set to false.
  Bundles in `config.yml` may name nodes either way.
- **Items:** cranes, wands, rods, plans and upgrades made before keep working. They keep their old names (such
  as Blueprint Wand) until they are crafted again.
- **Client mod:** the Fabric mod is now Survivalmatica too. Replace the old mod jar rather than keeping both.
  Old and new versions of the mod and plugin work together.
