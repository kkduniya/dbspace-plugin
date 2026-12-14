# DBSpace MCP configuration

Package: `@dbspacelibrary/mcp` (platform monorepo: `packages/mcp`)  
Auth: org API token `dbs_live_…` from Dashboard → Org → Settings → API tokens  
API: `https://dbspace.prpwebs.com/api/v1/...`

## Cursor / Claude Code

Copy [`mcp.json.example`](./mcp.json.example) into:

- Cursor user: `~/.cursor/mcp.json`  
- Cursor project: `.cursor/mcp.json`  
- Or your client’s equivalent MCP settings UI  

Restart the MCP client after saving.

## Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `DBSPACE_ACCESS_TOKEN` | yes | Org Bearer token |
| `DBSPACE_API_URL` | no | Default `https://dbspace.prpwebs.com` (use `http://localhost:3000` for local) |

## Tools

See https://dbspace.prpwebs.com/docs#mcp

- Read-only by default: `execute_sql` with `read_only=true`  
- DDL: `run_migration`  

## Local monorepo binary

```bash
cd /path/to/dbspace
pnpm mcp:build
```

Then point `command`/`args` at `packages/mcp/dist/index.js` as in the example file.
