# AGENTS.md — DBSpace Managed PostgreSQL

> Universal instructions for AI coding agents (**Cursor, Claude Code, Windsurf, Antigravity, Lovable, v0, Bolt, Codex**).

**Product:** DBSpace (`https://dbspace.prpwebs.com`) — Managed PostgreSQL with Direct SQL, Data API, Realtime, Queues, Cron, pgvector, Branching, and MCP.

## 1. Connection Patterns

### A. Server / Full-Stack (Next.js Server, v0, Express, Node.js, Workers)
- Env: `DATABASE_URL="postgresql://…"` (from **Dashboard → Project → Connect → Direct / Server**)
- SDK: `@dbspacelibrary/js`
```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  connectionString: process.env.DATABASE_URL!,
});

const rows = await db.sql`SELECT * FROM todos ORDER BY created_at DESC LIMIT 20`;
```

### B. Browser / Client-Only (Lovable, Vite, React SPA, Next.js `'use client'`)
- Env:
  - `VITE_DBSPACE_URL` or `NEXT_PUBLIC_DBSPACE_URL` → `https://dbspace.prpwebs.com/api/data/v1/<projectRef>`
  - `VITE_DBSPACE_PUBLISHABLE_KEY` or `NEXT_PUBLIC_DBSPACE_PUBLISHABLE_KEY` → `dbs_publishable_…`
- SDK (`@dbspacelibrary/js >= 0.2.0` ships a zero-Node browser bundle automatically):
```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  url: import.meta.env.VITE_DBSPACE_URL,
  publishableKey: import.meta.env.VITE_DBSPACE_PUBLISHABLE_KEY,
});

const { data, error } = await db.from('todos').select().limit(20);
```
- Plain `fetch` fallback (if SDK is not installed):
```ts
const res = await fetch(`${DBSPACE_URL}/todos?limit=20`, {
  headers: { apikey: DBSPACE_PUBLISHABLE_KEY },
});
const { data } = await res.json();
```

### C. ORMs (Prisma & Drizzle)
- Use `DATABASE_URL` in `.env.local` (server-side only).
- For Drizzle + `postgres.js` over PgBouncer, pass `{ prepare: false }`.

### D. MCP Server (`@dbspacelibrary/mcp`)
Supported in **Cursor**, **Claude Code**, **Windsurf**, and **Antigravity**:
```json
{
  "mcpServers": {
    "dbspace": {
      "command": "npx",
      "args": ["-y", "@dbspacelibrary/mcp"],
      "env": {
        "DBSPACE_ACCESS_TOKEN": "dbs_live_YOUR_ORG_TOKEN",
        "DBSPACE_API_URL": "https://dbspace.prpwebs.com"
      }
    }
  }
}
```
Preferred tool order: `list_projects` → `create_project` → `run_migration` → `get_connection_info`.

## 2. Modern Key Naming
- **Publishable key (`dbs_publishable_…`):** Safe in browser bundles with Data API.
- **Secret key (`dbs_secret_…`):** Server-only elevated Data API key.
- **Org API token (`dbs_live_…`):** MCP & Platform REST API (`/api/v1/...`), server/editor-only.
- **Postgres URI (`DATABASE_URL`):** Server-only.

## 3. Security Checklist
- Never put `DATABASE_URL`, `dbs_secret_…`, or `dbs_live_…` in frontend code or public git repos.
- Always parameterize SQL (`db.sql\`…\``).
- Confirm before destructive DDL (`DROP`, `TRUNCATE`).

Docs: https://dbspace.prpwebs.com/docs · AI Guides: https://dbspace.prpwebs.com/ai · LLMs: https://dbspace.prpwebs.com/llms-full.txt
