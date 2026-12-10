# Finding and removing builds

Every build a crane prints is recorded: whose it is, which schematic, where, when, and which blocks the crane
placed. Admins with `survivalmatica.admin.builds` can list them, teleport to them, and take them down.

## Listing

```
/schematic admin builds [player]
/schematic admin cranes [player]
```

Both list newest first, with clickable **Teleport** and **Remove** buttons. Both work from the console.

![The builds list](../images/admin-builds.png)

`/schematic admin here` tells you which build placed the block you are looking at.
`/schematic admin tp build <id>` and `/schematic admin tp crane <id>` take you next to it.

## Removing

```
/schematic admin remove <id>          # shows what would be removed
/schematic admin remove <id> confirm  # removes it
```

Removal:

- only takes out blocks the crane placed that are still the same block, so anything a player added or changed
  since stays;
- never touches containers, which may hold someone's things;
- works from the top down without block updates, so nothing pops off and drops, and spreads large builds over
  several ticks;
- stops the crane first if it is still building, and puts its schematic back in its barrel;
- does not refund the blocks, and does not put back ground the crane replaced.

Every removal is written to the server log.

## What counts as one build

A build lasts while its crane keeps printing the same schematic in the same place, across restarts too.
Loading another schematic, moving or turning the build area, or breaking the crane ends it. Instant and
creative prints are recorded as well.
