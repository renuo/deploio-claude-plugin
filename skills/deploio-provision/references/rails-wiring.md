# Rails-Specific Wiring for Deploio Backing Services

Post-provisioning configuration steps for Rails apps. Read this when the user has a Rails app and has just provisioned KVS or Bucket services.

---

## Reading natively-injected `NINE_*` vars

When a service is wired with `--service` (the preferred method), Deploio injects
`NINE_<TYPEPREFIX>_<ALIAS>_*` vars rather than `DATABASE_URL` / `REDIS_URL`. The
`<ALIAS>` is the `--service` reference name you chose (uppercased) — e.g.
`--service db=postgresdatabase/myapp-db` → `NINE_PGDB_DB_*`, and
`--service cache=keyvaluestore/myapp-cache` → `NINE_KVS_CACHE_*`. Examples below
assume aliases `db` and `cache`. Pick one of:

- **Database:** Postgres injects a ready-to-use `DSN` — point Rails at it directly.
  ```ruby
  # config/database.yml (production)
  production:
    url: <%= ENV['NINE_PGDB_DB_DSN'] %>   # Economy → NINE_PGDB_…; Business → NINE_PG_…
  ```
- **Or normalize once** in an initializer/entrypoint so the rest of the app keeps
  using the conventional names:
  ```ruby
  # config/initializers/deploio_services.rb
  ENV['DATABASE_URL'] ||= ENV['NINE_PGDB_DB_DSN']
  if (h = ENV['NINE_KVS_CACHE_FQDN'])
    ENV['REDIS_URL'] ||= "rediss://:#{ENV['NINE_KVS_CACHE_PASSWORD']}@#{h}:#{ENV['NINE_KVS_CACHE_PORT']}"
  end
  ```

## Sidekiq (after KVS provisioning)

Add an initializer that reads `REDIS_URL`. If you wired the KVS manually it is
already set; if you used `--service`, build it from the injected `NINE_KVS_*` vars
(or normalize as shown above). KVS requires TLS — use the `rediss://` scheme.

```ruby
# config/initializers/sidekiq.rb  (assumes --service cache=keyvaluestore/…)
redis_url = ENV['REDIS_URL'] ||
  "rediss://:#{ENV['NINE_KVS_CACHE_PASSWORD']}@#{ENV['NINE_KVS_CACHE_FQDN']}:#{ENV['NINE_KVS_CACHE_PORT']}"
Sidekiq.configure_server { |c| c.redis = { url: redis_url } }
Sidekiq.configure_client { |c| c.redis = { url: redis_url } }
```

Then add the Sidekiq worker process via deploio-manage:

```bash
nctl update app <name> --project <project> \
  --worker-job-name=sidekiq \
  --worker-job-command="bundle exec sidekiq" \
  --worker-job-size=mini
```

## Active Storage (after Bucket provisioning)

Configure Active Storage to use the Deploio bucket (S3-compatible):

```yaml
# config/storage.yml
deploio:
  service: S3
  access_key_id: <%= ENV['AWS_ACCESS_KEY_ID'] %>
  secret_access_key: <%= ENV['AWS_SECRET_ACCESS_KEY'] %>
  region: <%= ENV['AWS_REGION'] %>
  bucket: <%= ENV['S3_BUCKET'] %>
  endpoint: <%= ENV['S3_ENDPOINT'] %>
  force_path_style: true
```

Then set the storage service in `config/environments/production.rb`:

```ruby
config.active_storage.service = :deploio
```

> `force_path_style: true` is required — Deploio's S3-compatible storage uses path-style URLs, not subdomain-style.
