`ENABLE_VANILLA`

Polyam-glitch doesn't have the vanilla flavour enabled by default.
In order for the vanilla flavour to be usable `ENABLE_VANILLA=true` has to be set.
Similar to `RAILS_ENV` this var is used before loading of `.env` files.

> :warning: **Run** `assets:precompile` **with** `ENABLE_VANILLA=true` **before starting services as otherwise people selecting vanilla will receive errors**
```bash
# Precompile assets
ENABLE_VANILLA=true RAILS_ENV=production bundle exec rails assets:precompile
```

```systemd
# Service files
Environment="ENABLE_VANILLA=true"
```

`DISABLED_SKINS`

Polyam-glitch allows skins to be disabled. This is intended for single-user instances, where having multiple skins doesn't make sense. \
It takes a comma-separated list of skin names. Note: their internal, or folder, names, so i.e `fairy-floss`, `oatstodon`, `homogay`. \
The `system` and therefor `default` and `mastodon-light` skins can't be disabled \
As with `ENABLE_VANILLA` assets need to be precompiled when changing this variable to avoid errors due to missing assets. \
It is also used before reading `.env` files.
```bash
DISABLED_SKINS="fairy-floss,oatstodon" RAILS_ENV=production bundle exec rails assets:precompile
```

```systemd
# Service files
Environment="DISABLED_SKINS='fairy-floss,oatstodon'"
```

`TRENDS_TOOT_HALFLIFE`

Changes the score half-life for trending toots. Defaults to 4. \
Lower value recommended for larger instances.

