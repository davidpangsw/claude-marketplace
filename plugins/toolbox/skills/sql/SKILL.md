---
name: sql
description: Use when the user wants a SQL query generated against one of their databases. Uses DBHub MCP for live schema, optionally reads any DB docs the user references, copies the result to clipboard. Triggers on "/sql", "write a query for", "generate sql for".
---

# SQL

Generate a SQL query against the user's database, copy it to the clipboard, never execute it.

## Preflight (stop on any failure)

1. **DBHub MCP must be available.** Scan available tools for `mcp__dbhub*`. If none, STOP and say:
   *"DBHub MCP is not configured. Install it (https://github.com/bytebase/dbhub) and register the connection in your Claude settings before using this skill."*
   Do not fall back. Do not guess schema. Do not proceed.

2. **Target database must be identified.** If the user named one, use it. If only one DBHub connection exists, use it. Otherwise, ask.

3. **DB notes / docs (optional, judgment-based).** Schemas often hide quirks — soft-deletes, denormalizations, naming conventions. If you are aware of any relevant docs from the prompt or conversation context, read them and state the assumption explicitly before doing so. Do not search, infer paths, or guess filenames. If no context points to docs, proceed with schema only.

## Generation

1. Use DBHub to fetch live schema for the *relevant tables only* — never dump the whole DB.
2. Cross-check against any docs you read. If a doc contradicts the schema, prefer the doc (it encodes tribal knowledge).
3. Write the SQL.

## Output

1. Copy via Bash: `echo '<sql>' | pbcopy`
2. Print the SQL to chat for verification.
3. Print one line: `Copied to clipboard.`

## Never do

- Execute the SQL. The user pastes it.
- Skip preflight, even "just to help quickly".
- Hallucinate columns or tables. If unsure, ask DBHub again.
- Ignore docs you've read because the schema "looks fine".
