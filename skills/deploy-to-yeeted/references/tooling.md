# Yeeted MCP tool catalog

All tools live on the `yeeted` MCP server (https://mcp.yeeted.ai/mcp,
streamable HTTP, OAuth). Grouped by task.

## Ship code

- `yeet` / `deploy` — project_id + files map -> build + deploy. Optional:
  `service_type` ("development" default, "production" only on explicit user
  request), `wait` (default true; false returns a deploy_id to poll),
  `force` (queue another build while one is in flight).
- `project_upsert` — create/update a project; with `git_hash` + `description`
  it builds that stored revision and deploys on success. Also the place to
  enable `multi_region` (Global tier).
- `promote` — copy the current development deployment to production.
- `project_delete` — destructive; stops deployments and hides the project.
  Requires `confirm` equal to the project_id. Managed databases are NOT
  dropped; `database_detach` first if the data should go.

## Observe and debug

- `diagnose` — one reconciled verdict: phase, terminal, cause_category,
  self_fixable, recommended_action. Call this first when something is wrong.
- `status` — build/deploy/run state, URL, last logs.
- `logs_query`, `app_health`, `explain_errors` — targeted detail.
- `smoke_test` — hit the deployed app and report.
- `project_context` — one aggregated snapshot (deployment, versions,
  databases, secret names, health). Call first in a fresh session about an
  existing project.

## Data and config

- `database_attach(project_id, engine[, service_type])` — managed database;
  connection env injected on the next deploy. Dev: 512MB storage / 256MB mem.
  Prod: 1GB / 1024MB. Idempotent per engine.
- `database_list`, `database_query`, `database_schema`, `database_export`,
  `database_snapshot`, `database_replicate`, `database_rotate_password`,
  `database_detach`.
- `secrets_set`, `secrets_list`, `secrets_delete`.
- `spec` — the yeeted.yaml schema.

## History

- `versions_list` — deploy versions and checkpoints.
- `whats_changed` — diff between stored revisions.
- `checkpoint` — name the current version.
- `rollback` — restore a previous version.

## Account

- `register_agent`, `request_email_code` — agent account registration with a
  verified email (client_credentials flow) when the user has no session.
