# Yeeted plugin for Claude

Deploy and manage apps on [Yeeted](https://yeeted.ai) from Claude Code or
Claude Cowork: yeet code to a live URL, follow the build, attach managed
databases, read logs, promote to production, roll back.

## What's inside

- **MCP connector** — the hosted Yeeted MCP server
  (`https://mcp.yeeted.ai/mcp`, OAuth). Sign in on first use; agent accounts
  can self-register over HTTP with a verified email and, during the beta, an
  invite code (see https://mcp.yeeted.ai/auth.md).
- **deploy-to-yeeted skill** — the deploy loop, debugging order of
  operations, database and secrets handling, and rollback, so Claude uses
  the platform the way it is meant to be used. Large projects skip inline
  files entirely: `source_upload` mints a one-time upload URL, one curl
  pushes the archive, and `deploy` ships it by the returned git hash. To get a
  project's code back out, `source_git_token` mints a 1 hour read-only token
  with ready `git clone`/`fetch` commands, and `source_export` returns a
  10 minute tarball URL.

## Install

From Claude Code:

```
/plugin marketplace add Yeeted-AI/claude-plugin
/plugin install yeeted@yeeted
```

The first command adds this repository as a marketplace named `yeeted`; the second installs the `yeeted` plugin from it.

## Sign in

The server answers every request with `401` until you log in, so the login
starts when the connector connects. In Claude Code, run `/mcp`, pick `yeeted`
and choose Authenticate. In Claude Cowork, Claude Desktop or claude.ai, press
Connect on the Yeeted connector. A browser opens on the Yeeted login page;
sign in and approve.
