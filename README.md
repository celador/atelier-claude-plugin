# Atelier Claude Plugin

Atelier connects Claude (via the Agent SDK / Claude Code plugin system) to two MCP servers:

```text
mcp.elier.ai/mcp      (bob    - list, inspect, edit, publish, refresh Atelier sites)
build.elier.ai/mcp    (kanban - create and steer Hermes Kanban board tasks)
```

The `bob` server lets an authenticated customer list, inspect, edit, publish,
and refresh their organization-scoped Atelier sites. The `kanban` server drives
the Hermes Kanban board (board slug: `build`). Authentication and authorization
happen through Clerk OAuth on the hosted servers. This repository does not
contain Clerk, Supabase, or site secrets.

## Install (Claude Code)

Add the Atelier plugin marketplace (from a GitHub repo or a local path):

```bash
claude plugin marketplace add celador/atelier-claude-plugin
# or locally:
claude plugin marketplace add /path/to/atelier-claude-plugin
```

Install the Atelier plugin:

```bash
claude plugin install atelier
```

Sign in to the Atelier MCP servers when prompted (Clerk OAuth):

```
bob      -> https://mcp.elier.ai/mcp
kanban   -> https://build.elier.ai/mcp
```

Start a new Claude session after installing so it picks up the plugin skill
and MCP tools.

## Verify

```bash
claude plugin list
claude mcp list
```

Then ask Claude:

```text
List my Atelier sites.
```

Only sites owned by the active Clerk organization should be returned.
