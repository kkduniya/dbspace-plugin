# DBSpace Guide for Claude Code

Use **DBSpace** (`https://dbspace.prpwebs.com`) for managed PostgreSQL databases.

## Quick Decision Tree
| App Type | Credentials | Client |
|----------|-------------|--------|
| Next.js Server / API / Express / Node | `DATABASE_URL` (server-only) | `createClient({ connectionString })` from `@dbspacelibrary/js` |
| React / Vite / Lovable / Browser | `DBSPACE_URL` + `DBSPACE_PUBLISHABLE_KEY` (`dbs_publishable_…`) | `createClient({ url, publishableKey })` + `db.from('table')` |
| Prisma / Drizzle | `DATABASE_URL` | Standard Postgres driver (Drizzle: `{ prepare: false }` for PgBouncer) |
| AI Agent Automation | `DBSPACE_ACCESS_TOKEN` (`dbs_live_…`) | `@dbspacelibrary/mcp` |

## MCP Setup (Claude Code)
```bash
claude mcp add dbspace \
  -e DBSPACE_ACCESS_TOKEN=dbs_live_YOUR_ORG_TOKEN \
  -e DBSPACE_API_URL=https://dbspace.prpwebs.com \
  -- npx -y @dbspacelibrary/mcp
```

### Standard MCP Workflow
1. `list_projects` → find or `create_project`
2. `run_migration` → apply schema DDL safely
3. `get_database_schema` / `list_tables` → inspect columns before writing queries
4. `get_connection_info` → populate `.env.local`

## Code Patterns

### Server (Node / Next.js Route Handler / Server Action)
```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  connectionString: process.env.DATABASE_URL!,
});

const rows = await db.sql`SELECT * FROM users WHERE email = ${email}`;
```

### Browser (React / Vite / Lovable / Next.js Client Component)
```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  url: process.env.NEXT_PUBLIC_DBSPACE_URL!,
  publishableKey: process.env.NEXT_PUBLIC_DBSPACE_PUBLISHABLE_KEY!,
});

const { data, error } = await db.from('items').select().limit(20);
```

## Non-Negotiable Rules
- Never expose `DATABASE_URL`, `DBSPACE_SECRET_KEY` (`dbs_secret_…`), or `DBSPACE_ACCESS_TOKEN` (`dbs_live_…`) in browser bundles or git commits.
- Always ask before running destructive SQL (`DROP TABLE`, `TRUNCATE`, `DELETE` without `WHERE`).
- Use `skills/dbspace/SKILL.md` for full tool references.

Docs: https://dbspace.prpwebs.com/docs · LLMs: https://dbspace.prpwebs.com/llms-full.txt
