# DBSpace MCP, AI Agent Rules & Skills

> **The Database for AI Builders.**  
> Build with your favorite AI coding tools. Store your data with DBSpace.  
> **One database. Every AI builder.** — Managed PostgreSQL · Data API · MCP · Realtime · Queues · Cron · pgvector · Branching

This public repository contains everything you need to connect **Cursor, Claude Code, Claude Desktop, Windsurf, Antigravity, Lovable, v0, Bolt, ChatGPT, and Codex** to **DBSpace** managed PostgreSQL — including MCP config, agent skills, `.cursorrules`, `CLAUDE.md`, `AGENTS.md`, SDK snippets, and copy-paste prompts.

| Resource | URL |
|----------|-----|
| Production Dashboard | https://dbspace.prpwebs.com |
| Free Signup (3 projects, never auto-paused) | https://dbspace.prpwebs.com/signup |
| Full Documentation | https://dbspace.prpwebs.com/docs |
| Migration Guides (Supabase · MongoDB · Custom DB) | https://dbspace.prpwebs.com/docs/migrate |
| AI Builders Hub | https://dbspace.prpwebs.com/ai |
| Concise AI Context (`llms.txt`) | https://dbspace.prpwebs.com/llms.txt |
| Complete Single-File Docs (`llms-full.txt`) | https://dbspace.prpwebs.com/llms-full.txt |
| JavaScript / TypeScript SDK (`npm`) | https://www.npmjs.com/package/@dbspacelibrary/js |
| MCP Server Package | `@dbspacelibrary/mcp` |

---

## Where Can You Use DBSpace? (Tool & Stack Matrix)

| Tool / Platform | Best Connection Method | Files / Keys to Use |
|-----------------|------------------------|---------------------|
| **Cursor** | MCP (`@dbspacelibrary/mcp`) + SDK | `~/.cursor/mcp.json`, `.cursorrules`, `skills/dbspace/SKILL.md` |
| **Claude Code** | MCP (`claude mcp add`) + SDK | `CLAUDE.md`, `.agents/skills/dbspace/SKILL.md` |
| **Claude Desktop** | MCP (`claude_desktop_config.json`) | `DBSPACE_ACCESS_TOKEN` (`dbs_live_…`) |
| **Windsurf (Cascade)** | MCP (`mcp_config.json`) + SDK | `AGENTS.md`, `mcp/mcp.json.example` |
| **Antigravity** | MCP (`mcp_config.json`) + SDK | `AGENTS.md`, `mcp/mcp.json.example` |
| **Lovable (React + Vite)** | Browser Data API (HTTP + Publishable Key) | `VITE_DBSPACE_URL` + `VITE_DBSPACE_PUBLISHABLE_KEY` (`dbs_publishable_…`) |
| **Bolt.new** | Browser Data API or Server `DATABASE_URL` | `VITE_DBSPACE_*` (browser) or `DATABASE_URL` (server) |
| **v0 (Next.js App Router)** | Server `DATABASE_URL` + optional Client Data API | `DATABASE_URL` (Server Actions/Routes) + `NEXT_PUBLIC_DBSPACE_*` |
| **ChatGPT / Codex / Custom Agents** | `llms-full.txt` + `AGENTS.md` + SDK | `https://dbspace.prpwebs.com/llms-full.txt` |
| **ORMs (Prisma / Drizzle / TypeORM)** | Direct PostgreSQL URI | `DATABASE_URL` (Connect → Direct / ORM) |

---

## Step 1 — Get Your DBSpace Credentials

1. Sign up free at **https://dbspace.prpwebs.com/signup** (Free plan: 3 projects, 500 MB each, **never auto-paused**).
2. Create a project and click **Connect** (5 tabs: **Framework · Server · Direct · ORM · MCP**).
3. Understand the 4 credential types:

| Credential | Prefix / Format | Browser Safe? | Where to Get It |
|------------|-----------------|---------------|-----------------|
| `DBSPACE_URL` | `https://dbspace.prpwebs.com/api/data/v1/<ref>` | Yes | Project → **Connect → Framework / Server** |
| `DBSPACE_PUBLISHABLE_KEY` | `dbs_publishable_…` | Yes | Project → **Connect → Framework / Server** |
| `DBSPACE_SECRET_KEY` | `dbs_secret_…` | **No (Server only)** | Project → **Connect → Server** |
| `DATABASE_URL` | `postgresql://user:pass@host:5432/db?sslmode=require` | **No (Server only)** | Project → **Connect → Direct / ORM / Server** |
| `DBSPACE_ACCESS_TOKEN` | `dbs_live_…` | **No (Editor/MCP only)** | Org → **Settings → API Tokens** |

> DBSpace uses modern **Publishable (`dbs_publishable_…`)** and **Secret (`dbs_secret_…`)** keys instead of legacy `anon` / `service_role` keys.

---

## Step 2 — Setup Guide by AI Tool

### 1. Cursor IDE

**A. Configure MCP** — add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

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

**B. Add Cursor rules & skill to your app repo:**
- Copy [`.cursorrules`](./.cursorrules) → your project root `.cursorrules`
- Copy [`skills/dbspace/SKILL.md`](./skills/dbspace/SKILL.md) → `.cursor/skills/dbspace/SKILL.md`

**C. Restart Cursor and try this prompt:**
> Use DBSpace MCP to create a project named `crm`, run a migration creating `customers` and `orders` tables, fetch `DATABASE_URL`, and wire `@dbspacelibrary/js` in a Next.js App Router app.

---

### 2. Claude Code & Claude Desktop

**A. Claude Code (1-command CLI setup):**
```bash
claude mcp add dbspace \
  -e DBSPACE_ACCESS_TOKEN=dbs_live_YOUR_ORG_TOKEN \
  -e DBSPACE_API_URL=https://dbspace.prpwebs.com \
  -- npx -y @dbspacelibrary/mcp
```

**B. Add Claude instructions & skill to your app repo:**
- Copy [`CLAUDE.md`](./CLAUDE.md) → your project root `CLAUDE.md`
- Copy [`.agents/skills/dbspace/SKILL.md`](./.agents/skills/dbspace/SKILL.md) → `.claude/skills/dbspace/SKILL.md`

**C. Claude Desktop:**
Paste the same `mcpServers.dbspace` JSON block into `claude_desktop_config.json` and restart Claude Desktop.

---

### 3. Windsurf (Cascade)

1. Open Windsurf MCP settings (`mcp_config.json`) and paste the JSON from [`mcp/mcp.json.example`](./mcp/mcp.json.example) with your `dbs_live_…` token.
2. Copy [`AGENTS.md`](./AGENTS.md) into your project root so Cascade always uses DBSpace SDK & security patterns.

---

### 4. Antigravity

1. Open Antigravity MCP config (`mcp_config.json`) and paste the JSON from [`mcp/mcp.json.example`](./mcp/mcp.json.example) with your `DBSPACE_ACCESS_TOKEN` (`dbs_live_…`).
2. Copy [`AGENTS.md`](./AGENTS.md) into your workspace root.
3. Ask Antigravity:
   > Using DBSpace MCP, inspect my projects, create tables with `run_migration`, and wire `@dbspacelibrary/js`.

---

### 5. Lovable & Bolt (React / Vite Browser Apps)

Browser-only React/Vite apps **cannot** hold raw Postgres `DATABASE_URL` passwords or open TCP sockets. Use DBSpace's **Data API + Publishable Key** instead:

1. In DBSpace Dashboard → **Connect → Framework → React / Vite / Lovable**, copy:
   - `VITE_DBSPACE_URL` (`https://dbspace.prpwebs.com/api/data/v1/<projectRef>`)
   - `VITE_DBSPACE_PUBLISHABLE_KEY` (`dbs_publishable_…`)
2. Add both env vars in Lovable / Bolt project settings.
3. Paste this prompt into Lovable / Bolt:
   > Use DBSpace managed PostgreSQL via the browser-safe Data API. Env vars: `VITE_DBSPACE_URL` and `VITE_DBSPACE_PUBLISHABLE_KEY`. Install `@dbspacelibrary/js` (`>= 0.2.0`) and use `createClient({ url, publishableKey })` with `db.from('table').select()/insert()/update()/delete()`. Never put `DATABASE_URL` in browser code.

```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  url: import.meta.env.VITE_DBSPACE_URL,
  publishableKey: import.meta.env.VITE_DBSPACE_PUBLISHABLE_KEY,
});

const { data, error } = await db.from('todos').select().limit(20);
```

*(Zero Node.js dependencies — `@dbspacelibrary/js@0.2.0+` automatically resolves its browser bundle in Vite/Lovable. Plain `fetch()` against `VITE_DBSPACE_URL/<table>` with header `apikey: VITE_DBSPACE_PUBLISHABLE_KEY` also works without installing any package.)*

---

### 6. v0 (Next.js App Router)

1. In DBSpace Dashboard → **Connect → Framework → Next.js / v0**, copy:
   - `DATABASE_URL` for Server Components, Server Actions, and Route Handlers
   - `NEXT_PUBLIC_DBSPACE_URL` + `NEXT_PUBLIC_DBSPACE_PUBLISHABLE_KEY` for optional Client Component queries
2. Paste this prompt into v0:
   > Use DBSpace (https://dbspace.prpwebs.com) as the PostgreSQL database. Install `@dbspacelibrary/js`. Use `createClient({ connectionString: process.env.DATABASE_URL! })` in Server Components / Server Actions / Route Handlers, and `createClient({ url, publishableKey })` only if querying from `'use client'` components.

---

### 7. ChatGPT & Claude.ai Web Connectors (Remote Streamable HTTP MCP)

ChatGPT Apps/Connectors and Claude.ai Web Connectors connect directly over HTTPS (no local `npx` needed):

- **Remote MCP Server URL:** `https://dbspace.prpwebs.com/api/mcp`
- **Auth Header:** `Authorization: Bearer dbs_live_YOUR_ORG_TOKEN` *(or `https://dbspace.prpwebs.com/api/mcp?token=dbs_live_YOUR_ORG_TOKEN` if custom headers are not available)*

**Claude Code one-line Remote HTTP install:**
```bash
claude mcp add --transport http dbspace https://dbspace.prpwebs.com/api/mcp \
  --header "Authorization: Bearer dbs_live_YOUR_ORG_TOKEN"
```

### 8. Codex & Any Other AI Agent

- Copy [`AGENTS.md`](./AGENTS.md) into your repository root.
- Or point your agent / Custom GPT at:
  - Concise overview: `https://dbspace.prpwebs.com/llms.txt`
  - Complete single-file docs: `https://dbspace.prpwebs.com/llms-full.txt`

---

## Step 3 — Application Code Examples

### Server SQL (`@dbspacelibrary/js` — Next.js Server, Node.js, Express)

```bash
npm install @dbspacelibrary/js
```

```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  connectionString: process.env.DATABASE_URL!,
});

// Safe parameterized SQL
const users = await db.sql`SELECT * FROM users WHERE email = ${email}`;

// Standard query
const { rows } = await db.query('SELECT * FROM users LIMIT 20');
```

### Browser Data API (`@dbspacelibrary/js >= 0.2.0` — React, Vite, Lovable, Next.js Client)

```ts
import { createClient } from '@dbspacelibrary/js';

export const db = createClient({
  url: process.env.NEXT_PUBLIC_DBSPACE_URL!,
  publishableKey: process.env.NEXT_PUBLIC_DBSPACE_PUBLISHABLE_KEY!,
});

// SELECT · INSERT · UPDATE · DELETE
const { data } = await db.from('todos').select().eq('done', 'false').limit(20);
await db.from('todos').insert({ title: 'Launch on DBSpace', done: false });
await db.from('todos').update({ done: true }).eq('id', '1');
await db.from('todos').delete().eq('id', '1');
```

### Direct HTTP Data API (curl / fetch / Python / Mobile)

```bash
curl "https://dbspace.prpwebs.com/api/data/v1/<projectRef>/todos?limit=20" \
  -H "apikey: dbs_publishable_YOUR_KEY"
```

### ORMs (Prisma & Drizzle)

- **Prisma (`prisma/schema.prisma`):**
  ```prisma
  datasource db {
    provider = "postgresql"
    url      = env("DATABASE_URL")
  }
  ```
- **Drizzle (`src/db/index.ts`):**
  ```ts
  import { drizzle } from 'drizzle-orm/postgres-js';
  import postgres from 'postgres';

  // Disable prepared statements when connecting through PgBouncer
  const client = postgres(process.env.DATABASE_URL!, { prepare: false });
  export const db = drizzle(client);
  ```

---

## Complete MCP Tools Reference (`@dbspacelibrary/mcp`)

| Category | Tools |
|----------|-------|
| **Projects** | `list_projects`, `get_project`, `create_project`, `get_connection_info`, `get_project_status` |
| **Schema & SQL** | `list_tables`, `get_database_schema`, `execute_sql` *(read-only by default)*, `run_migration` *(DDL)* |
| **Queues (PGMQ)** | `list_queues`, `create_queue`, `send_queue_message`, `read_queue_messages` |
| **Cron Jobs** | `list_cron_jobs`, `create_cron_job`, `delete_cron_job` |
| **Vectors (pgvector)** | `list_vector_collections`, `create_vector_collection`, `search_vectors` |
| **Branching (Team)** | `list_branches`, `create_branch`, `delete_branch` |

> Running locally from the platform monorepo before npm publish? Build with `pnpm mcp:build` and set `"command": "node", "args": ["/ABS/PATH/to/dbspace/packages/mcp/dist/index.js"]`. See [`mcp/configuration.md`](./mcp/configuration.md).

---

## Migrating to DBSpace

Full step-by-step migration guides + copy-paste AI prompts are live at **https://dbspace.prpwebs.com/docs/migrate**:

- **From Supabase** (`#supabase`): `pg_dump --schema=public --no-owner --no-privileges` → `pg_restore` → swap to `DBSPACE_URL` + `DBSPACE_PUBLISHABLE_KEY` / `DATABASE_URL` + `@dbspacelibrary/js`.
- **From MongoDB** (`#mongodb`): Map collections to relational + GIN-indexed `JSONB` tables → `mongoexport` → idempotent `@dbspacelibrary/js` importer.
- **From Custom DB — AWS RDS, Neon, Railway, Render, VPS Postgres, or MySQL** (`#custom`): `pg_dump`/`pg_restore` (or `pgloader` for MySQL) + sequence sync + low-downtime cutover checklist.

---

## Repository Layout

```text
dbspace-plugin/
├── README.md                        # Complete setup & usage guide (this file)
├── server.json                      # Official MCP Registry manifest (registry.modelcontextprotocol.io)
├── smithery.yaml                    # Smithery one-click directory manifest (smithery.ai)
├── .cursorrules                     # Drop into any Cursor project root
├── CLAUDE.md                        # Drop into any Claude Code project root
├── AGENTS.md                        # Universal agent guide (Windsurf, Antigravity, Lovable, v0, Codex)
├── .cursor-plugin/plugin.json       # Cursor plugin manifest
├── .claude-plugin/plugin.json       # Claude plugin manifest
├── .agents/skills/dbspace/SKILL.md  # Agent skill (Claude / universal)
├── skills/dbspace/SKILL.md          # Agent skill (Cursor-friendly copy)
├── mcp/
│   ├── configuration.md             # MCP env & local binary guide
│   └── mcp.json.example             # Ready-to-copy MCP JSON config
└── examples/
    └── README.md                    # Usage examples
```

---

## Security Best Practices

- Never commit `.env`, `DATABASE_URL`, `DBSPACE_SECRET_KEY` (`dbs_secret_…`), or `DBSPACE_ACCESS_TOKEN` (`dbs_live_…`).
- Never use `DATABASE_URL` or `DBSPACE_SECRET_KEY` in browser bundles — use `DBSPACE_PUBLISHABLE_KEY` (`dbs_publishable_…`) + Data API.
- `execute_sql` in MCP defaults to **read-only**; always review destructive DDL (`DROP`, `TRUNCATE`) before confirming.
- Rotate keys anytime from **Dashboard → Project → Connect → Server → Rotate keys** or **Org → Settings → API Tokens**.

---

## Support & Links

- Website & Dashboard: https://dbspace.prpwebs.com
- Documentation: https://dbspace.prpwebs.com/docs
- Migration Guides: https://dbspace.prpwebs.com/docs/migrate
- Email: dbspace.org@gmail.com
- License: MIT
