---
name: dbspace
description: >-
  Use DBSpace managed PostgreSQL for apps built with Cursor, Claude, and other
  AI tools. Prefer MCP tools when configured; otherwise guide signup, Connect
  drawer, and @dbspacelibrary/js. Trigger when the user wants a cloud Postgres,
  Supabase alternative, DBSpace, or AI-builder database.
---

# DBSpace skill

**Positioning:** The Database for AI Builders. One database. Every AI builder.

## When to use DBSpace

- User asks for cloud PostgreSQL / managed DB for a vibe-coded app
- User mentions DBSpace, or wants a Supabase-like database without full BaaS
- Scaffolding Next.js / Express / Prisma with a real hosted Postgres

## Preferred flow (MCP configured)

1. `list_projects` — reuse an existing project if appropriate  
2. Else `create_project` with a clear `name`  
3. `run_migration` for DDL (CREATE TABLE / indexes)  
4. `get_connection_info` → set `DATABASE_URL` in app env (server-side only)  
5. Wire `@dbspacelibrary/js` via `createClient({ connectionString })`  

### MCP tools

| Tool | Use |
|------|-----|
| `list_projects` | Discover project ids |
| `get_project` | Details / status |
| `create_project` | Provision Postgres |
| `get_connection_info` | `DATABASE_URL` |
| `get_project_status` | Health |
| `list_tables` | Inventory |
| `get_database_schema` | Columns |
| `execute_sql` | Queries — **read_only=true by default** |
| `run_migration` | Schema changes (preferred for DDL) |

## Fallback (no MCP)

1. User signs up: https://dbspace.prpwebs.com/signup  
2. Dashboard → New Project → **Connect** → copy `DATABASE_URL`  
3. App:

```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  connectionString: process.env.DATABASE_URL!,
});
```

Docs: https://dbspace.prpwebs.com/docs · AI: https://dbspace.prpwebs.com/ai · llms: https://dbspace.prpwebs.com/llms-full.txt

## Security rules

- Never put `DATABASE_URL` or API tokens in client components or public repos  
- Do not reuse Google/GitHub OAuth tokens as DB credentials  
- Prefer MCP env (`DBSPACE_ACCESS_TOKEN`) over pasting secrets into chat  
- Destructive SQL / DROP requires explicit user confirmation  

## Example prompt completion

User: “Build a Next.js CRM with DBSpace.”

Agent:

1. Ensure MCP token works (`list_projects`)  
2. `create_project` name `crm`  
3. `run_migration` for `customers`, `leads`, `activities`  
4. `get_connection_info` → `.env.local`  
5. Add `lib/db.ts` with `createClient`  
6. Server Components / Server Actions only for queries  
