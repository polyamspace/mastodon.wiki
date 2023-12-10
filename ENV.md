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