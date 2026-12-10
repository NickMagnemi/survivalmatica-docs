# Testing a rank

Admins can see the plugin the way another rank sees it, without a second account. While a test runs, every
Survivalmatica permission is replaced by just what the rank gives, and the limits follow the rank's tier.

```
/schematic testas bundle.vip               # you, for 30 minutes
/schematic testas player Steve 1h          # Steve, for an hour
/schematic testas bundle.vip+tier.vip 10m  # several ranks at once
/schematic testas off [player]             # end it early
/schematic testas                          # are you testing, and how long is left
```

![Testing a rank](../images/testas.png)

A rank is `default` (nothing at all), `player`, `admin`, or any bundle or limits tier (`bundle.<name>`,
`tier.<name>`); tab completion lists them. Op and other plugins' permissions are left alone, so `/gamemode`,
WorldEdit and the like keep working. The action bar shows the rank and the time left.

## How long a test lasts

30 minutes, unless you give a time from `10s` to `24h` (`10m`, `1h30m`). A test also ends when the player logs
out or the server restarts. Nothing is saved, so no one is left with the wrong permissions.
`/schematic reload` applies changed bundles and tiers to tests in progress.

## Safety

- Testing needs `survivalmatica.admin.testas`, which comes only with the admin bundle, because it can give
  anyone any Survivalmatica rank for a while, including admin.
- An admin keeps `testas` during their own test, so they can always end it.
- A player you test who could not use `testas` does not get it. Their test ends when the time is up, when they
  log out, or when you end it.
- Starting and ending every test is written to the server log.
