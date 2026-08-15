# Yeeted plugin for Claude

Deploy and manage apps on [Yeeted](https://yeeted.ai) from Claude Code or
Claude Cowork: yeet code live in seconds, follow the build, attach managed
databases, read logs, promote to production, roll back.

## What's inside

- **MCP connector** — the hosted Yeeted MCP server
  (`https://mcp.yeeted.ai/mcp`, OAuth). Sign in on first use; agent accounts
  can self-register with a verified email.
- **deploy-to-yeeted skill** — the deploy loop, debugging order of
  operations, database and secrets handling, and rollback, so Claude uses
  the platform the way it is meant to be used.

## Install

From Claude Code:

```
/plugin install yeeted@Yeeted-AI/claude-plugin
```

Or add this repository as a marketplace and pick `yeeted`.
