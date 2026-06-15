# Validation findings (nctl 1.17.0, org `timgrethler`)

Live validation of the env-injection feature against real nctl. Each finding lists
what the skill/SPEC currently says vs. reality, and the fix.

## Confirmed correct
- `--service name=kind/target-name` and `--delete-service <ref>` flags exist on
  `nctl update app` exactly as documented.
- Economy Postgres resource is `postgresdatabase` (✓ matches skill).

## Bugs to fix in the skill

1. **Business Postgres resource name is `postgres`, not `postgresql`.**
   - `nctl create postgres` / `nctl get postgres` are the real names.
   - Wrong in: `deploio-provision/SKILL.md` (tier table, Business block, manage
     commands), `SPEC.md` §6 table, the `--service` kind list.
   - Same likely applies to MySQL Business = `mysql` (verify; that one may be right).

2. **Postgres version flag is `--postgres-version`, not `--pg-version`.**
   - Wrong in: `deploio-provision/SKILL.md` Business block.

3. **There is a `--print-connection-string` flag** on `postgresdatabase` (and
   likely `postgres`) that returns a ready-to-use `DATABASE_URL`.
   - Nine's own examples use it: `DATABASE_URL="$(nctl get postgresdatabase <name> --print-connection-string)"`.
   - Our skill hand-builds the URL from `--print-user`/`--print-password`/FQDN
     instead. Prefer `--print-connection-string` for the manual path.

4. **`--buildpack-stack=heroku|paketo` flag** for `create application` is not
   mentioned in our skill/executor. Heroku is default; Paketo via the flag.

5. **App create command:** `nctl create application` (alias `app`) — both work.

## Environment constraint (not a skill bug, but affects testing)
- **Business Postgres is NOT entitled on org `timgrethler`**: `create postgres`
  fails with `admission webhook ... resource in location not allowed, available
  locations: []`. Tried `nine-cz41` (default) and `nine-es34` — both return an
  **empty** available-locations list, confirming it's an org entitlement issue,
  not a location issue. Only Economy (`postgresdatabase`) is available here.
  Validate the `PG` (Business) identifier on an entitled org later.

## ✅ VALIDATED (Economy path, live, nctl 1.17.0)

The native `--service` injection **works**. `nctl update app injtest --service
db=postgresdatabase/injtest-db` → after a fresh release, the container had:

```
NINE_PGDB_DB_FQDN=managedvirtualmachine-0c778bb.mesh.nineapis.ch
NINE_PGDB_DB_PORT=5432
NINE_PGDB_DB_USER=d600599_0f9c936
NINE_PGDB_DB_PASSWORD=********
NINE_PGDB_DB_CA_CERT=-----BEGIN CERTIFICATE-----…
NINE_PGDB_DB_DSN=postgresql://USER:PASS@FQDN:5432/DBNAME?sslmode=require
```

- `psql "$NINE_PGDB_DB_DSN"` connected + authenticated (server returned SQL parse
  errors, i.e. the connection was live). Connectivity from the app container ✓.
- `DSN` is a ready-to-use connection string with `?sslmode=require`.
- Economy PG keys confirmed: `FQDN PORT USER PASSWORD CA_CERT DSN` (6).
- `<kind>` token `postgresdatabase` accepted by `--service` ✓.

### 🔴 CRITICAL naming correction (docs + our SPEC are WRONG)

The injected var name uses the **service reference ALIAS**, NOT the target
resource name. Pattern is:

```
NINE_<TYPEPREFIX>_<ALIAS>_<KEY>
```

- `--service db=postgresdatabase/injtest-db` → `NINE_PGDB_DB_*` (alias `db`),
  NOT `NINE_PGDB_INJTEST_DB_*` (resource name).
- TYPEPREFIX for Economy PG = `PGDB` ✓ (as guessed).
- Implication: the alias you pick in `--service <alias>=…` directly controls the
  var names — choose stable, meaningful aliases (e.g. `db`, `cache`).
- The nine.ch docs example (`cache=keyvaluestore/my-kvs` → `NINE_KVS_MY_KVS_*`)
  appears to be **wrong/outdated**; real behaviour is alias-based. Re-verify KVS
  before documenting, but assume alias-based everywhere.

### 🟡 Operational: attach does not roll the pod

`--service` updates the app spec but the **running replica keeps the old env**.
The `NINE_*` vars only appear after a new release rolls. A plain attach did not
recreate the pod within minutes; `--retry-release` (or any real new release) did.
The provision skill must trigger/await a fresh release after `--service`, and the
verify step must exec into the NEW pod.

## Other
- nctl installed **1.17.0**; latest is **v1.18.0** (2026-05-08). Slightly behind;
  feature works on 1.17.0 regardless.
- Buildpack (heroku stack) images include `bash` and `psql` — handy for verify/exec.
- `nctl exec ... -- <cmd>` mangles commands containing `()` and nested quotes
  (it eval-echoes the command). Verify commands should avoid parens / use stdin
  pipes. Affects deploio-cli exec patterns.
- `nctl get releases <app>` errored ("resource not found"); `nctl get releases -p
  <project>` (list) works. Check the per-app releases syntax used in skills.

## Pre-existing carryover (from earlier review)
- KVS TLS port 6379 vs 6380 (fixed in repo).
- Invalid app sizes in executor (fixed).
- `sslmode=require` vs `verify-full` inconsistency (open).
- `deploio-cli.md` `project_suffix` vs coordinator `org` contract (open).
