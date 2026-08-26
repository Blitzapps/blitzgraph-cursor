---
name: blitzgraph
description: Use this when connecting to BlitzGraph, writing BQL queries or mutations, editing schema/kinds, or operating spaces, portals, and workflows through the BlitzGraph MCP.
---

# BlitzGraph

BlitzGraph is a graph + document backend. Agents talk to it with typed JSON (BQL), not SQL.

## Connect

Hosted MCP: `https://blitzgraph.com/mcp`

- Streamable HTTP `POST /mcp`. Do not send `mcp-session-id`.
- OAuth via CIMD (URL client ids). No DCR.
- Required scope: `mcp`.
- A grant is one database + namespace. Use `$subspace` / `opts.defaultSubspace` inside that namespace.

## Query shape

```json
{ "$kinds": "User", "$filter": { "age": { "$gte": 18 } }, "$fields": ["name", { "$expand": "posts" }] }
```

Prefer MCP tools (`data.query`, `data.mutate`, `schema.*`, `docs.*`) over inventing HTTP calls. Read `docs.overview` or `blitzgraph://schema/current` before guessing field names.
