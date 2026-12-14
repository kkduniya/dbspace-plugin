---
name: dbspace
description: >-
  Use DBSpace managed PostgreSQL for AI-built apps. Prefer MCP tools; otherwise
  guide Connect + @dbspacelibrary/js. Trigger for cloud Postgres / DBSpace /
  Supabase-alternative database setup.
---

# DBSpace skill (Claude / agents)

Same instructions as Cursor skill — see repository root `skills/dbspace/SKILL.md`.

**Quick path**

1. MCP: `create_project` → `run_migration` → `get_connection_info`  
2. App: `createClient({ connectionString: process.env.DATABASE_URL! })` from `@dbspacelibrary/js`  
3. Server-side only  

**Links**

- https://dbspace.prpwebs.com/ai  
- https://dbspace.prpwebs.com/docs#mcp  
- https://dbspace.prpwebs.com/llms-full.txt  
