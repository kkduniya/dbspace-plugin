# DBSpace Plugin

> **The Database for AI Builders.**  
> Build with your favorite AI coding tools. Store your data with DBSpace.  
> **One database. Every AI builder.**

Installable instructions + MCP config for **Cursor**, **Claude Code**, Windsurf, and other agents — Supabase-style.

| Resource | URL |
|----------|-----|
| Production | https://dbspace.prpwebs.com |
| AI landing | https://dbspace.prpwebs.com/ai |
| Docs (MCP) | https://dbspace.prpwebs.com/docs#mcp |
| Platform | https://github.com/kkduniya/dbspace |
| MCP package | `@dbspacelibrary/mcp` (in platform monorepo `packages/mcp`) |

## Quick start (5 minutes)

### 1. Create an API token

1. Sign in → Org → **Settings** → **API tokens**
2. Create token → copy `dbs_live_…` once

### 2. Add MCP to Cursor

Project or user `mcp.json`:

```json
{
  "mcpServers": {
    "dbspace": {
      "command": "npx",
      "args": ["-y", "@dbspacelibrary/mcp"],
      "env": {
        "DBSPACE_ACCESS_TOKEN": "dbs_live_YOUR_TOKEN",
        "DBSPACE_API_URL": "https://dbspace.prpwebs.com"
      }
    }
  }
}
```

Until the MCP package is on npm, use the built binary from the platform repo:

```json
{
  "mcpServers": {
    "dbspace": {
      "command": "node",
      "args": ["/ABS/PATH/to/dbspace/packages/mcp/dist/index.js"],
      "env": {
        "DBSPACE_ACCESS_TOKEN": "dbs_live_YOUR_TOKEN",
        "DBSPACE_API_URL": "https://dbspace.prpwebs.com"
      }
    }
  }
}
```

See [`mcp/configuration.md`](./mcp/configuration.md) and [`mcp/mcp.json.example`](./mcp/mcp.json.example).

### 3. Load the agent skill

- **Cursor:** copy [`skills/dbspace/SKILL.md`](./skills/dbspace/SKILL.md) into your project `.cursor/skills/dbspace/SKILL.md` (or add this repo as context).
- **Claude:** see [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) and [`.agents/skills/dbspace/SKILL.md`](./.agents/skills/dbspace/SKILL.md).

### 4. Prompt the agent

> Create a Next.js CRM using DBSpace. Create customers, leads, and activities tables. Wire `DATABASE_URL` with `@dbspacelibrary/js`.

Expected tools: `list_projects` / `create_project` → `run_migration` → `get_connection_info` → app env.

## Repo layout

```
dbspace-plugin/
├── README.md
├── .cursor-plugin/plugin.json
├── .claude-plugin/plugin.json
├── .agents/skills/dbspace/SKILL.md
├── skills/dbspace/SKILL.md          # Cursor-friendly copy
├── mcp/
│   ├── configuration.md
│   └── mcp.json.example
└── examples/
    └── README.md
```

## Security

- Never commit real `DBSPACE_ACCESS_TOKEN` values
- Prefer MCP env over pasting tokens into chat
- `execute_sql` defaults to **read-only**; use `run_migration` for DDL

## License

MIT
