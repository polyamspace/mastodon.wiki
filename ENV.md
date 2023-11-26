`ENABLE_VANILLA`

Polyam-glitch doesn't have the vanilla flavour enabled by default.
In order for the vanilla flavour to be usable `ENABLE_VANILLA=true` has to be set.
Similar to `RAILS_ENV` this var is used before loading of `.env` files.

```bash
# Precompile assets
ENABLE_VANILLA=true RAILS_ENV=production bundle exec rails assets:precompile
```

```systemd
# Service files
Environment="ENABLE_VANILLA=true"
```