---
name: deploy-to-yeeted
description: Deploy, debug and manage apps on the Yeeted platform. Use when the user says "yeet it", "deploy to yeeted", "put this app live", "promote to production", "attach a database", "why is my deploy failing", "roll back my app", or otherwise wants to ship or operate code on Yeeted.
---

# Deploy to Yeeted

Yeeted runs each app in its own isolated microVM with a managed URL, optional
managed databases, logs, secrets and rollback. Every action below is a tool on
the connected `yeeted` MCP server. If the tools are missing, tell the user to
enable the Yeeted connector and sign in (OAuth) first.

## The loop

1. `yeet` (or `deploy`) with `project_id` and a `files` map (relative path ->
   full content). Development is the default and is always the right first
   step. No Dockerfile is needed; the stack is auto-detected. The app must
   listen on `0.0.0.0` and honor `$PORT`.
2. `status(project_id)` to follow the build and get the URL. On failure it
   returns the build log; fix the code and yeet again.
3. `smoke_test(project_id)` to prove the deployed app answers.
4. `promote(project_id)` only when the user explicitly wants production.
   Production is always-on and supervised (auto-relaunch on crash).

Never re-send a yeet while one is building — `status` first, `force: true`
only if the in-flight build is genuinely stale.

## When something is wrong

Call `diagnose(project_id)` FIRST. It reconciles build/deploy/run state into
one verdict with `cause_category`, `self_fixable` and a
`recommended_action` — trust it over cross-checking status/logs yourself.
`self_fixable=false` means the failure is platform-side: do not "fix"
blameless app code. For detail: `logs_query`, `app_health`, `explain_errors`.

## Databases

`database_attach(project_id, engine)` provisions a managed database (postgres,
mysql, mariadb, mongodb, redis) and injects `DATABASE_URL` plus engine env
vars on the NEXT deploy — so attach, then yeet again. Apps must read
`DATABASE_URL`, never hardcode localhost. `database_list` shows what is
attached; a `purge_after` date on a database means the plan no longer covers
it and it will be DELETED after that date — warn the user prominently.

## Configuration

- Secrets: `secrets_set` / `secrets_list`. Values are injected as env vars on
  the next deploy and are never shown back.
- `yeeted.yaml` in the file map declares port, health-check path, env and
  database needs — call `spec` for its schema.
- History: `versions_list`, `whats_changed`, `checkpoint`, `rollback`.

For the full tool catalog and argument details, read
`references/tooling.md`. For platform behavior details (pools, tiers,
build isolation), read `references/platform-notes.md`.
