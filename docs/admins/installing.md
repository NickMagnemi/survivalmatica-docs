# Installing

## Requirements

- A **Paper** server for Minecraft 26.3 (Folia is not supported for cranes yet; saving and uploading work there).
- **Java 25**.
- Optional: **LuckPerms** to give ranks their permissions, and **GriefPrevention** to keep cranes inside claims.

## Steps

1. Put `Survivalmatica-<version>.jar` in your server's `plugins/` folder and restart.
2. The plugin creates `plugins/Survivalmatica/` with `config.yml` and an empty `library/` folder.
3. Give your players the player bundle. Players get **no** permissions by default:

    ```
    /lp group default permission set survivalmatica.player true
    ```

4. Try it: craft a crane, or run `/schematic crane` as an admin.

Ops get the admin bundle automatically. See [Permissions](permissions.md) for the ready-made bundles and every
feature switch.

## What it stores

Everything lives in `plugins/Survivalmatica/`:

| File or folder | Holds |
|---|---|
| `config.yml` | All settings. See [Configuration](configuration.md) |
| `blueprints/` | Every player's saved schematics |
| `library/` | Your server library. See [Schematic library](library.md) |
| `cranes.yml` | Every crane: owner, position, loaded schematic and progress |
| `builds/` | Every printed build. See [Finding and removing builds](builds.md) |
| `build-history.yml` | When builds were started, for daily limits |

## Safety by design

- The client is never trusted. The server checks every limit and works out material lists itself.
- Uploaded and imported files are read with strict size limits, and container contents, books and other hidden
  block data are stripped. A deny-list (command blocks, barriers, bedrock, spawners, portals and more) keeps
  dangerous blocks out, and you can add to it.
- Every printed block is placed as the crane's owner through a normal block-place event, so claim and logging
  plugins work as usual.
- Uploads, rejections and denials are written to an audit log.
