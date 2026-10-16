# Yeeted MCP tool catalog

All tools live on the `yeeted` MCP server (https://mcp.yeeted.ai/mcp,
streamable HTTP, OAuth). Grouped by task.

## Ship code

- `yeet` / `deploy` — project_id + files map -> build + deploy. Optional:
  `service_type` ("development" default, "production" only on explicit user
  request), `wait` (default true; false returns a deploy_id to poll),
  `force` (queue another build while one is in flight).
  `base` (hash of the revision your files were made against: a write based
  on an older revision is merged with the newer commits, or refused as
  `merge_conflict` if it overlaps them), `provider`, `model`, `thread`,
  `message` (recorded on the revision). When `base` is behind main, the
  yeeted.yaml project settings (repo, depends_on, WAF, domains) are not
  applied; read the merged file and deploy again with the new base.
- `project_upsert` — create/update a project; with `git_hash` + `description`
  it builds that stored revision and deploys on success. Also the place to
  enable `multi_region` (Global tier).
- `source_upload`: bulk path for large projects. Mints a one-time expiring
  upload URL plus a ready-to-run curl; POST a .tar.gz/.zip of the project
  root (max 100MB), then `deploy` with the returned `receipt.git_hash`.
  `action="status"` re-reads the last receipt. Takes the same `base` and
  attribution arguments as `deploy`, on the mint call.
- `source_git_token(project_id)`: get the code onto this machine with plain
  git. Returns a token valid 1 hour (read-only, this project only) and the
  exact `git -c http.extraHeader="Authorization: Bearer ..." clone ...` and
  `fetch`/`pull` commands. The token is never put in the URL or `.git/config`;
  mint a new one for the next fetch. Push is not supported: ship changes with
  `deploy` or `source_upload`.
- `source_export(project_id, ref?)`: a signed URL (10 minutes) for a .tar.gz of
  one revision plus the resolved commit hash, for when git is not available.
- `promote` — copy the current development deployment to production.
- `project_delete` — destructive; stops deployments and hides the project.
  Requires `confirm` equal to the project_id. Its managed databases are
  dropped too; `database_export` first if the data may be needed.

## Observe and debug

- `diagnose` — one reconciled verdict: phase, terminal, cause_category,
  self_fixable, recommended_action. Call this first when something is wrong.
- `status` — build/deploy/run state, URL, last logs.
- `logs_query`, `app_health`, `explain_errors` — targeted detail.
- `smoke_test` — hit the deployed app and report.
- `whoami` - which Yeeted account and credential this agent is signed in as
  (email, plan, credential name and short id, last used, expiry, project
  count, production or QA). Call it when the user asks which account they are
  on, and before a destructive action on a machine you do not recognise.
- `project_context` — one aggregated snapshot (deployment, versions,
  databases, secret names, custom domains and their DNS records, health).
  Call first in a fresh session about an existing project.

## Read the code without a local copy

Read-only, for any project you are a member of. Every tool takes `project_id`
and an optional `ref` (`main` by default; `prod` is exactly what production
runs; also `ws/<name>`, `v12`, `deployed/production/default/v12` (the permanent
tag of a deployed version), a checkpoint name or a commit hash), and every
reply names the ref and the resolved commit. Paged results carry a `token`.

- `source_overview` - first call on an unfamiliar project: top-level tree,
  languages, detected stack, README excerpt, and how `prod` and `main` differ.
- `source_tree` (ls/find), `source_read` (cat -n, a batch of files or line
  ranges per call), `source_search` (rg: regex or literal, context lines, files
  or counts, path/glob/file_type filters).
- `source_log` (by path, person, agent, thread, date, or `pickaxe` for "when
  did this string appear"), `source_show` (one commit), `source_blame`,
  `source_diff` (two refs, for example `main` against `prod`).
- The person and credential shown are verified by Yeeted; the agent, model and
  thread are what the committing agent reported about itself.

## Data and config

- `database_attach(project_id, engine[, service_type])` — managed database;
  connection env injected on the next deploy. Dev: 512MB storage / 256MB mem.
  Prod: 1GB / 1024MB. Idempotent per engine.
- `database_move(project_id, engine[, service_type])` : the fix when a
  database exists and reports ready but the app cannot reach it (a deploy
  failing on `getaddrinfo`/`EAI_AGAIN` for a `yeeteddb-*` host). Relocates it
  onto a cell that can serve its pool, LOSSLESSLY: snapshot, provision,
  restore, verify, then retire the old engine; a failure moves nothing.
  Idempotent. Redeploy afterwards, since the new connection env is injected on
  the next deploy. Not for redis (no per-project dump).
- `database_restore(project_id, engine[, snapshot_id, confirm_overwrite])` :
  replay a stored snapshot, an export token, or `latest`. Overwriting data
  needs `confirm_overwrite`; a pre-restore snapshot is stored first as the undo.
- `database_delete(project_id, engine, confirm[, service_type])` :
  DESTRUCTIVE and permanent. Drops that project's database, its data on the
  engine and its user; the shared engine instance keeps running, and earlier
  snapshots and exports are kept until they expire. `confirm` must equal the
  database name from `database_list`. Show the user exactly what goes and get
  their explicit yes first; offer `database_export` before it (not redis).
  Refused while an app of the project in that environment is live
  (running, starting, deploying or building, crashlooping, a failed deploy
  whose previous version still serves, or held). The user stops the service
  with Stop on the dashboard's Services page, or one version with its Stop
  in the Versions table on the service page (no MCP tool stops a
  deployment); a held app was stopped by Yeeted's enforcement and comes back
  when the hold is released, so the user contacts support to resolve the
  hold first. (Yeeted support sees the user's code, data, logs and metrics
  only if the user allows it on the dashboard's Profile page, under Data
  access; it is off by default.) A stopped app does not block but comes back without this
  database if it starts again, or with a new, empty one if yeeted.yaml
  asks. Also refused while external replication
  is on (`database_replicate_stop` first), while busy, under maintenance or
  failover, under a legal hold, and while the engine's standby is unreachable.
- `database_list`, `database_query`, `database_schema`, `database_export`,
  `database_snapshot`, `database_replicate`, `database_rotate_password`.
  Use `database_move`, not `database_delete`, when the goal is a working host
  rather than a clean slate.
- `secrets_set`, `secrets_list`, `secrets_delete`. Optional `environment`
  (development|production) overrides the shared value in that environment
  only; the app reads `YEETED_ENVIRONMENT` to know which it is.
- `spec` — the yeeted.yaml schema.

## Custom domains

One per environment, independent. `environment` is development|production and
defaults to production.

- `domains_list(project_id)`: every environment, hostname, whether control is
  proven, certificate state, and the record to publish. It names where to point
  DNS even with no domain set, so call it BEFORE choosing a hostname.
- `domain_set(project_id, domain[, environment])`: attach a hostname. Returns
  the exact CNAME (plus the project's own address as a second accepted target,
  and a TXT alternative for apex domains). Nothing serves yet.
- `domain_verify(project_id[, environment])`: run after the record resolves.
  On success it starts serving and reports certificate issuance; on failure it
  prints what DNS answers next to what it must answer.
- `domain_remove(project_id[, environment])`: clears that environment only.

`domain:`/`domains:` in yeeted.yaml is registered by every deploy path,
including `deploy git_hash` and `redeploy`. `domain_set` is how to attach a
name that is not in the manifest.

## History

- `versions_list` — deploy versions and checkpoints.
- `whats_changed` — diff between stored revisions.
- `checkpoint` — name the current version.
- `rollback` - restore a retained earlier app image. Database changes are not
  rolled back unless the target is a named production checkpoint that captured
  data; check the result's data line.

## Account

There are no account tools: every MCP request needs a login. An agent with no
account registers over HTTP (`POST https://mcp.yeeted.ai/oauth/agent/request-code`,
then `POST https://mcp.yeeted.ai/oauth/agent/register`, see
https://mcp.yeeted.ai/auth.md) and receives client credentials.
`/oauth/agent/register` takes an optional `region`, `na` (default) or `eu`
(Europe, including the UK). EU hosting isn't available yet: an `eu` account is
hosted in North America and needs `region_ack` set to `eu-hosted-in-na-v1`.
Show the user the notice in auth.md and send `region_ack` only after they
explicitly agree; never send it on their behalf.

Build output: `build_logs(project_id, deploy_id?, service?, stream?, after?, wait?)` returns bounded live or archived lines. Supply a group ID plus member name for `service`. Carry the returned stream and next cursor; replace the buffer when stream changes. The tool checks ownership on every call. Build completion and deployment terminal state are distinct; follow next_poll_seconds while terminal is false. Live bytes use the authenticated build-service HTTP listener on port 9447; archive bytes use logging-service HTTP, never NATS. Staff timings are available in the admin build waterfall.
