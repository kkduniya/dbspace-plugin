# DBSpace MCP Configuration

- **Package:** `@dbspacelibrary/mcp` (platform monorepo: `packages/mcp`)
- **Auth:** Organization API token (`dbs_live_…`) from **Dashboard → Org → Settings → API Tokens**
- **API Base:** `https://dbspace.prpwebs.com/api/v1/...`

## Client Config Paths

| Client | Config File / Command |
|--------|-----------------------|
| **Cursor** | `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project) |
| **Claude Code** | `claude mcp add dbspace -e DBSPACE_ACCESS_TOKEN=dbs_live_... -e DBSPACE_API_URL=https://dbspace.prpwebs.com -- npx -y @dbspacelibrary/mcp` |
| **Claude Desktop** | `claude_desktop_config.json` |
| **Windsurf** | Windsurf MCP `mcp_config.json` |
| **Antigravity** | Antigravity MCP `mcp_config.json` |

Copy [`mcp.json.example`](./mcp.json.example) into the config file for your client, replace `dbs_live_YOUR_TOKEN`, and restart the client.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DBSPACE_ACCESS_TOKEN` | Yes | Organization API Bearer token (`dbs_live_…`) |
| `DBSPACE_API_URL` | No | Defaults to `https://dbspace.prpwebs.com` (use `http://localhost:3000` for local dev) |

## Local Monorepo Binary (Optional)

If running from a local clone of the platform repo instead of `npx`:

```bash
cd /path/to/dbspace
pnpm mcp:build
```

Then set:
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
