---
name: deploy-to-yeeted
description: Deploy, host, debug and manage apps on the Yeeted platform. Use when the user says "deploy my app", "host this", "publish my site", "make it live", "put it online", "yeet it", "deploy to yeeted", "put this app live", "promote to production", "attach a database", "why is my deploy failing", "roll back my app", or otherwise wants to ship or operate code on Yeeted.
---

# Deploy to Yeeted

Yeeted runs each app in its own isolated microVM with a managed URL, optional
managed databases, logs, secrets and rollback. Every action below is a tool on
the connected `yeeted` MCP server. If the tools are missing, tell the user to
enable the Yeeted connector and sign in (OAuth) first.

## The loop

1. `yeet` (or `deploy`) with `project_id` and a `files` map (relative path ->
   full content). Development is the default and is always the right first
   step. Common stacks with supported source layouts are auto-detected.
   For unrecognized source layouts, include a Dockerfile. The app must
   listen on `0.0.0.0` and honor `$PORT`. A Vite/React project with its own
   server (a start script that runs a server file, or a server entry plus a
   database driver, a non-80 port or a required database) builds as a Node
   server that also builds the frontend. A static site is served by nginx on
   port 80, so a yeeted.yaml port other than 80 fails its build, and a
   required database it cannot use gets a build-log warning.
2. `status(project_id)` to follow the build and get the URL. On failure it
   returns the build log; fix the code and yeet again.
3. `smoke_test(project_id)` to prove the deployed app answers.
4. `promote(project_id)` only when the user explicitly wants production.
   Production is always-on and supervised (auto-relaunch on crash). It needs
   Small Business or higher, which is not on sale during the beta, so most
   accounts cannot use it yet; stay on development until then.

Never re-send a yeet while one is building — `status` first, `force: true`
only if the in-flight build is genuinely stale.

## Large projects: upload an archive, deploy by hash

When the project is too big to send as an inline `files` map (a CodeIgniter or
Rails tree, any repo checkout), do not type files into `deploy`. Instead:

1. `source_upload(project_id)` mints a one-time, expiring upload URL and
   returns a ready-to-run curl command.
2. Run that curl from the machine with the code (or hand it to the user): it
   POSTs a `.tar.gz` or `.zip` of the project root (max 100MB; exclude
   `node_modules`, `vendor`, `.venv` since dependencies install at build
   time). The response JSON carries `receipt.git_hash`.
3. `deploy(project_id, git_hash=<that hash>)` builds and ships the stored
   revision with no files map. Lost the response? `source_upload(project_id,
   action="status")` re-reads the receipt.

Pass `base` (the hash the last deploy reply or `versions_list` gave you) on
every whole-tree write, `deploy`/`yeet` with `files` and `source_upload`. If
newer commits exist, non-overlapping edits are merged with yours; overlapping
ones are refused as `merge_conflict`, listing the paths and commits, and nothing
is written: re-apply your change on the current code and retry with the current
hash. Optional `provider`, `model`, `thread` and `message` record who made the
revision.

## Get the code of an existing project

The project exists on Yeeted but the folder is empty or stale:

1. `source_git_token(project_id)` returns a token (valid 1 hour, read-only,
   this project only) and the commands. Clone with the header form it prints:
   `git -c http.extraHeader="Authorization: Bearer <token>" clone
   https://git.yeeted.ai/<project>.git`. Do not put the token in the URL or
   run `git config` with it: the server refuses credentials in the URL, and
   the header form keeps the token out of `.git/config`.
2. To refresh later, call `source_git_token` again and run the printed
   `git -c http.extraHeader=... fetch origin` (or `pull --ff-only origin main`)
   inside the clone. An "expired" or 401 answer means mint a new token.
3. No git on the machine? `source_export(project_id, ref)` returns a curl that
   downloads a .tar.gz of one revision (URL valid 10 minutes) and the commit
   hash it resolved. Follow-up work should name that commit.
4. Push is not supported. Ship changes with `deploy` or `source_upload`.

## When something is wrong

Call `diagnose(project_id)` FIRST. It reconciles build/deploy/run state into
one verdict with `cause_category`, `self_fixable` and a
`recommended_action` — trust it over cross-checking status/logs yourself.
`self_fixable=false` means the failure is platform-side: do not "fix"
blameless app code. For detail: `logs_query`, `app_health`, `explain_errors`.

## Databases

`database_attach(project_id, engine)` provisions a managed database (postgres,
mysql, mariadb, mongodb, redis; the Beta plan, and Developer plan and up once
paid plans open after the beta; Free has none) and
injects its env vars on the NEXT deploy, so attach, then yeet again:
`DATABASE_URL` for postgres, mysql and mariadb, `MONGODB_URL` for mongodb,
`REDIS_URL` plus `REDIS_KEY_PREFIX` for redis (every key must start with the
prefix). Apps must read these, never hardcode localhost. Redis cannot be
exported, snapshotted or moved. `database_list` shows what is
attached; a `purge_after` date on a database means the plan no longer covers
it and it will be DELETED after that date — warn the user prominently.

If a database is attached and "ready" but the app cannot reach it (the deploy
fails with `getaddrinfo`/`EAI_AGAIN` on a `yeeteddb-*` host), the engine is on
a cell this workload cannot route to. Call `database_move(project_id, engine)`,
then redeploy. It keeps the data. Never reach for `database_delete` there: it
DROPS the database.

## Configuration

- Secrets: `secrets_set` / `secrets_list`. Values are injected as env vars on
  the next deploy and are never shown back. A secret is shared by both
  environments unless you pass `environment: development|production`, which
  overrides the shared value in that environment only; the app reads
  `YEETED_ENVIRONMENT` to tell which one it is running in.
- `yeeted.yaml` in the file map declares port, health-check path, env and
  database needs — call `spec` for its schema.
- Custom domains: `domain_set(project_id, domain, environment)` attaches a
  hostname to one environment and returns the exact DNS record to create; once
  it resolves, `domain_verify(project_id, environment)` starts it serving and
  issues the certificate. `domains_list` shows both environments and names
  where to point DNS before a name is chosen; `domain_remove` clears one.
  Nothing serves until verify passes, and no dashboard visit is needed.
- History: `versions_list`, `whats_changed`, `checkpoint`, `rollback`.

For the full tool catalog and argument details, read
`references/tooling.md`. For platform behavior details (pools, tiers,
build isolation), read `references/platform-notes.md`.
