# Deploio Skills — Specification

The canonical, compact contract for this plugin. Read this first when working on
the skills; it captures the architecture, the shared conventions, the full `nctl`
command surface, and the platform facts — so you don't need to re-read all five
`SKILL.md` files (~3200 lines) to make a change. The `SKILL.md` files remain the
runtime source of truth for *behaviour*; this file is the source of truth for
*contracts and invariants*. When they disagree, fix the skill to match this spec.

---

## 1. What this plugin is

Five Claude Code skills that deploy and operate apps on **Deploio** (Nine Internet
Solutions' PaaS) via the **`nctl`** CLI. Minimum nctl: **v1.16.0**.

| Skill | Owns | Does NOT own |
|---|---|---|
| `deploio-deploy` | First-time deploy: git URL → live HTTPS app | Updating existing apps |
| `deploio-manage` | Day-2 ops: env, scale, workers, jobs, domains, logs, exec, rollback | First deploy; diagnosing breakage; provisioning |
| `deploio-debug` | Diagnose + fix crashes, build/release/runtime failures | Routine ops on a healthy app |
| `deploio-provision` | Backing services: Postgres, MySQL, KVS, OpenSearch, S3 buckets + env wiring | App config unrelated to services |
| `deploio-ci-cd` | Service accounts + CI workflow files (auto-deploy on push) | Manual one-off deploys |

Single executor agent: **`deploio-cli`** (tools: Bash, Read; `permissionMode: bypassPermissions`).

---

## 2. Architecture invariants

1. **Coordinator pattern.** Skills NEVER run `nctl` themselves. They spawn
   `deploio-cli` agents with `mode: bypassPermissions` for all execution.
2. **Plain-language UX.** Coordinators never show raw `nctl` to the user; agents
   own the CLI on the user's behalf. Calm, direct tone — no "Great news!".
3. **Progressive disclosure.** `SKILL.md` stays lean; content specific to the
   running app's code/stack (framework defaults, language wiring, per-service
   config) lives in `references/` and is read on demand — only the file matching
   the detected framework/service, never all of them.
4. **Agents must not block.** Inside `deploio-cli`, never use `--follow` or
   `--watch` — they block forever, for every log type. Poll with `--since 10s` / repeated `get`.
5. **Confirm before impact.** Plan card + `AskUserQuestion` before create,
   destructive exec, scaling, deletes. Read-only ops (logs/inspect) need no confirm.
6. **Background monitors.** Long operations spawn a monitor agent in parallel with
   the executor; coordinator stays responsive.

---

## 3. Naming & inference contract (shared by deploy/manage/debug/provision/ci-cd)

Autoinfer before asking. From the repo:

```
git remote get-url origin    # repo name only — NOT the org
nctl auth whoami             # active org = the *-marked entry
```

Derived identifiers — **these are invariants; every skill must agree**:

- **org** = the `*`-marked entry from `nctl auth whoami` (NOT the git URL host/owner).
- **project** = a project inside that org. A project name is globally unique across
  all of Deploio, so an org prefix keeps it unambiguous — the name after the prefix is
  free and not tied to the repo. For an existing app, discover the project
  (`nctl get projects`) instead of deriving it. For a new deploy the skills suggest
  `<org>-<repo>` (e.g. `renuotest-myapp`) as a default, **never bare `<repo>`**
  (rationale: github.com/ninech/deploio-skills/issues/1).
- **app** = the name of the application on Deploio. This is **not** something you can
  read off git — it is whatever the application is called. For an existing app, look it
  up (`nctl get app --project <project>`) rather than guessing; if exactly one app is in
  the project use it, if several ask which. For a new deployment the user chooses the
  name at create time (the repo name is one reasonable choice, not a rule).

The executor (`deploio-cli`) is always given the **full `project`**
and passes it via `--project` on every command — it never re-derives or switches it.

Infer the org and project and state them inline; discover or confirm the app rather
than assuming a name. Only ask if there is no git remote or a later nctl call fails
because the org doesn't exist. Plan cards MUST show **Organization, Project, App**
(all three, in that order).

> Terminology: Deploio's top-level grouping is an **organization** (`nctl auth
> set-org`). Time-triggered jobs are **scheduled jobs**, not "cron jobs".

---

## 4. Platform facts

Canonical values — fix any skill that disagrees.

**Instance sizes** (set at create or via `nctl update app --size`):

| Size | RAM | CPU | ~CHF/mo |
|---|---|---|---|
| `micro` | 256 MiB | 0.125 | 8 |
| `mini` | 512 MiB | 0.25 | 16 |
| `standard-1` | 1 GiB | 0.50 | 32 |
| `standard-2` | 2 GiB | 0.75 | 58 |

These four are the canonical **app** sizes. `standard`, `standard-4` are not valid
app sizes and must not appear in any skill or in `deploio-cli`. (Build-time
resourcing is a separate, unverified concept — don't invent a flag value for it.)

**Auto-injected platform vars (every app):** `PORT`, `DEPLOIO_APP_NAME`,
`DEPLOIO_PROJECT_NAME`, `DEPLOIO_RELEASE_NAME`.

**Other facts:**
- Ephemeral storage: 2 GiB/app. Exceeding it or RAM → exit code **137** (OOM).
- Buildpack apps have restricted writable paths (e.g. `/workspace/tmp`); Dockerfile apps control their own FS.
- Only the `web` key in a Procfile is respected.
- Logs retained 30 days.
- **Locations are all in the Zürich metro area** (NOT Prague/Barcelona — a common misread of the `cz`/`es` codes):
  - `nine-cz41`, `nine-cz42` — ColoZüri data centres in Altstetten, Zürich (`cz` = ColoZüri, not Czechia)
  - `nine-es34` — NTT data centre in Rümlang, Zürich
  - (`nine-cz01` also exists.) Object storage region string is always `us-east-1` regardless of physical location.
- Default framework ports: Rails 3000, Node 3000, Django/Flask 8000, PHP 8080, Go 8080, Docker = `EXPOSE`/8080.
- `nctl logs app` `--type` accepts `all` (default), `app`, `build`, `worker_job`, `deploy_job`, `scheduled_job`. For build logs prefer the dedicated `nctl logs build` — it takes a build name, or `--application-name <app>` to pick that app's latest build — but `nctl logs app --type build` works too. `--follow` only makes sense in an interactive terminal for continuously-running types (`app`, `worker_job`); on run-and-exit types (`build`, `deploy_job`, `scheduled_job`) it blocks with no output. Agents never follow (§2.4).
- **`Ready=True` ≠ latest build succeeded.** Any update (even env-only) can trigger a rebuild against git HEAD that fails silently while the app stays Running on a prior build. Always check `nctl get builds` + which build the live release is pinned to.
- Buildpack (heroku-stack) images include `bash` and `psql` — handy for `exec`-based verification.
- **`nctl exec ... -- <cmd>` mangles commands containing `()` or nested quotes** (it eval-echoes the remote command). Verify commands must avoid parens (use `\conninfo`, `select 1`) or pipe SQL via stdin (`bash -lc 'echo "select 1;" | psql "$DSN"'`). A server-side SQL error coming back still proves the connection is live.
- `nctl delete <resource>` prompts `[y|n]` interactively — agents must pass `--force` or the call fails with EOF.

---

## 5. nctl command surface (grouped)

**App lifecycle:** `create app`, `update app`, `get app [--output yaml|--output stats|--dns|--basic-auth-credentials]`, `copy application`, `delete app`, `get apps [--all-projects]`, `get builds`, `get releases`, `logs app`, `logs build`, `exec app`.

**Key `create/update app` flags:** `--git-url`, `--git-revision`, `--git-sub-path`,
`--git-ssh-private-key-from-file`, `--git-username/--git-password`, `--port`,
`--size`, `--replicas`, `--buildpack-stack=heroku|paketo` (default is **heroku** — note
the nctl 1.17.0 `--help` text wrongly says "paketo"; the platform default is heroku, which
is the stack with `bash`/`psql`, see §4), `--env=K=V` (runtime, repeatable/`;`-sep), `--sensitive-env=K=V`
(runtime secret), `--build-env=K=V` (build-time, triggers rebuild),
`--sensitive-build-env=K=V`, `--delete-env`/`--delete-build-env`,
`--basic-auth`, `--change-basic-auth-password`, `--hosts`,
`--health-probe-path`, `--health-probe-period-seconds`, `--delete-health-probe`,
`--deploy-job-command`, `--deploy-job-name`, `--deploy-job-timeout` (5m default, 30m max),
`--deploy-job-retries` (3 default, 5 max), `--deploy-job-enabled` (set false to disable
the deploy job — there is no `--delete-deploy-job`), `--worker-job-name/-command/-size`
(≤3/app), `--scheduled-job-name/-command/-schedule/-size/-retries/-timeout`, `--pause`
(stops all costs), `--language` and `--dockerfile`/`--dockerfile-path` (Dockerfile build),
`--retry-build`, `--retry-release`, `--service`/`--delete-service` (§6), delete variants
`--delete-worker-job`/`--delete-scheduled-job` (update app only).

**Retry semantics:** `--retry-build` = rebuild from git (build failed / deps /
build-env changed). `--retry-release` = re-run release+deploy job on existing
build (transient migration failure / config-only / restart).

**Services:** `create/get/update/delete` for `postgresdatabase` (Economy PG),
`postgres` (Business PG — **not** `postgresql`), `mysqldatabase` (Economy MySQL),
`mysql` (Business MySQL), `keyvaluestore`, `opensearch`, `bucket`, `bucketuser`.
Credential reads (verified against nctl 1.17.0 — flags differ by service kind):
- **postgres / postgresdatabase / mysql / mysqldatabase:** `--print-user`,
  `--print-password`, `--print-connection-string` (a ready connection URL),
  `--print-ca-cert`.
- **keyvaluestore:** `--print-token`, `--print-ca-cert`.
- **opensearch:** `--print-user`, `--print-password`, `--print-ca-cert`,
  `--print-snapshot-bucket`.
- **bucketuser:** `--print-credentials`, `--print-access-key`, `--print-secret-key`
  (S3 keys — *not* `--print-client-id`/`--print-client-secret`; those belong to
  service accounts, see Auth/CI).

Business Postgres flags: `--machine-type=nine-db-*`, `--postgres-version`
(**not** `--pg-version`), `--location` (default `nine-cz41`), `--allowed-cidrs`. **`nctl delete` prompts interactively — agents
must pass `--force`** (non-interactive shells get an EOF error otherwise).

**Auth/CI:** `auth login`, `auth whoami`, `auth set-org`, `auth set-project [--force]`,
`create/delete apiserviceaccount [--organization-access]`, and **`get apiserviceaccounts`
(plural — the singular `get apiserviceaccount` errors; alias `asa` works for all three)**.
Read v2 service-account credentials with `nctl get apiserviceaccounts <name>
--print-client-id` / `--print-client-secret` / `--print-token-url` (these print flags are
**v2-only**; v1 accounts error). CI env vars: `NCTL_API_CLIENT_ID`, `NCTL_API_CLIENT_SECRET`,
`NCTL_ORGANIZATION` (the latter holds the **project** name). Install in CI via the nine.ch
apt repo. v2 service accounts only (v1 expired 2025-12-01; needs nctl ≥1.12.1).

**Config layers:** Organization → Project → App (lower overrides). Project-wide
defaults via `nctl create/update/get config --project <project>`.

---

## 6. Backing services & env injection

Two ways to get service credentials into an app:

### 6a. Native service references (`--service`) — PREFERRED (beta)

`nctl create/update app <app> --service <alias>=<kind>/<target-name>` makes Deploio
**auto-inject** the credentials as env vars; remove with `--delete-service <alias>`.

- **Supported kinds (the nctl resource name):** `keyvaluestore`, `postgres`
  (Business PG), `postgresdatabase` (Economy PG), `mysql` (Business), `mysqldatabase`
  (Economy), `opensearch`. **Not** buckets.
- **Injected var names:** `NINE_<TYPEPREFIX>_<ALIAS>_<KEY>`, where `<TYPEPREFIX>`
  is the service-type prefix and **`<ALIAS>` is the `--service` reference name you
  chose** (uppercased, non-alphanumerics → `_`) — NOT the target resource name.
  - **Verified live (nctl 1.17.0):** `--service db=postgresdatabase/injtest-db` →
    `NINE_PGDB_DB_FQDN`, `NINE_PGDB_DB_PORT`, `NINE_PGDB_DB_USER`,
    `NINE_PGDB_DB_PASSWORD`, `NINE_PGDB_DB_CA_CERT`, `NINE_PGDB_DB_DSN`.
  - So the alias controls the var names — pick stable, meaningful aliases (`db`,
    `cache`). (The nine.ch docs example implying the resource name is in the var
    is wrong/outdated for the tested version.)
  - TYPEPREFIX: `KVS`, `PG` (Business PG), `PGDB` (Economy PG, verified), `MYSQL`
    (Business), `MYSQLDB` (Economy), `OS` (OpenSearch).
- **KEY suffixes by type:**
  - KVS: `FQDN PORT USER PASSWORD CA_CERT`
  - PostgreSQL (both tiers): `FQDN PORT USER PASSWORD CA_CERT DSN` (`DSN` = ready-to-use `postgresql://…?sslmode=require` string; verified)
  - MySQL (both tiers): `FQDN PORT USER PASSWORD CA_CERT`
  - OpenSearch: `FQDN USER PASSWORD CA_CERT`
- **Pod does NOT roll on attach.** `--service` updates the app spec but the running
  replica keeps its old env. The `NINE_*` vars only appear in a **new release** —
  trigger/await one (`--retry-release` or a real deploy) and verify the NEW pod.
- **Status:** beta, nctl-only (no Cockpit). Doc:
  https://docs.nine.ch/docs/deplo-io/configuration/deploio-connecting-to-services#injected-environment-variables

### 6b. Manual injection (`--env`) — FALLBACK

Extract creds (`--print-*`) and build the URL yourself, then
`nctl update app --env=KEY=VALUE`. Required for **buckets** (no `--service`
support) and for apps that demand a specific var name (`DATABASE_URL`,
`REDIS_URL`) that an ORM/library hard-codes.

> Apps consuming injected `NINE_*` vars: either read them directly, or set a small
> shim that maps them to the framework's expected var (see framework references).
> Postgres apps can use `NINE_PG…_DSN` / `NINE_PGDB…_DSN` directly as
> `DATABASE_URL`.

### Service quick-reference

| Service | Economy kind | Business kind | Manual var(s) | KVS/TLS notes |
|---|---|---|---|---|
| PostgreSQL | `postgresdatabase` | `postgres` | `DATABASE_URL` | port 5432, `?sslmode=require` |
| MySQL | `mysqldatabase` | `mysql` | `DATABASE_URL` (`mysql2://`) | port 3306 |
| KVS (Redis-compat) | — | `keyvaluestore` | `REDIS_URL` | **`rediss://`** TLS mandatory, port **6379**, self-signed cert → skip hostname verify |
| OpenSearch | — | `opensearch` (beta) | `OPENSEARCH_URL` | port 443, `https://` |
| Object storage | — | `bucket`+`bucketuser` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION=us-east-1`, `S3_BUCKET`, `S3_ENDPOINT` | path-style; region always `us-east-1`; endpoints `<loc>.objects.nineapis.ch` |

Tier note: Economy = shared, no `--allowed-cidrs`; Business = dedicated VM
(`--machine-type=nine-db-*`), supports `--allowed-cidrs` (use `0.0.0.0/0` by
convention — TLS + creds are the real security layer). Workers share the app's
env, so an injected KVS var is picked up by Sidekiq automatically.

---

## 7. Per-skill flow shapes (phase contracts)

- **deploy:** Phase 0 pre-flight (context only) → 1 gather-context agent → 2 resolve blockers (+2b git creds, 2c org) → 3 plan card (read `references/<FRAMEWORK>.md`) → 4 spawn executor + monitor → 5 stay responsive. GitHub private repos = SSH keys (no HTTPS deploy tokens). Rails `SECRET_KEY_BASE`: executor generates via `openssl rand -hex 64` if missing.
- **manage:** Phase 0 identify op (lookup table) → 1 inspect → 2 confirm impactful → 3 execute → 4 watch release (all-three-signals rule from §4).
- **debug:** Phase 0 classify failure stage → 1 gather diagnostics (parallel agents OK) → 2 diagnose vs troubleshooting table → 3 exec deeper → 4 pull build image (build ok, release fails) → 5 apply fix + confirm.
- **provision:** Phase 0 identify service → 1 confirm plan → 2 create + inject (§6, prefer `--service`) → 3 verify connection → 4 next steps.
- **ci-cd:** Phase 0 gather → 1 confirm → 2 create service account → 3 write workflow file → 4 guide secrets → 5 next steps. Preview envs: per-PR app `pr-<n>`, services NOT copied.

---

## 8. Open items

Only genuinely-open work lives here; resolved items are removed (see git history
for what changed). **Live-verified so far:** Economy PostgreSQL and KVS — alias-based
naming (`NINE_<TYPE>_<ALIAS>_*`), `DSN`, KVS port `6379`, post-attach release roll.

- [ ] **Live-verify only (cannot fix by editing):** alias-based naming + TYPEPREFIX
  for **MySQL** (`MYSQL`/`MYSQLDB`) and **OpenSearch** (`OS`). Documented as expected;
  PG and KVS confirmed.
- [ ] **Live-verify only:** Business Postgres (`postgres`, prefix `PG`) — not
  entitled on the test org (`available locations: []`). Re-test on an entitled org.

---

## 9. Versioning & maintenance

Bump `"version"` in `.claude-plugin/plugin.json` (and the changed skill's
`metadata.version`) and push to `main`; the GitHub Actions workflow tags +
releases automatically.

The naming/inference block (§3) is duplicated across the deploy/manage/debug/
provision/ci-cd `SKILL.md` files. When you change it, keep all copies identical —
or factor it into a single `skills/shared/` reference and have each skill point at
it.
