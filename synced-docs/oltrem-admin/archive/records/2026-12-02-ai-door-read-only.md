---
title: "AI assistants read the portal with an API key (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-http/src/mcp.ts; packages/core-http/src/app.ts; modules/iam/src/keys.ts; packages/screens/src/api-keys.tsx; packages/core-http/test/mcp.test.ts]
---

# AI assistants read the portal with an API key

**Changed.** The portal answers the Model Context Protocol at `/hooks/api/mcp`, so Claude Code,
Cursor, VS Code, n8n, Copilot Studio and other MCP apps connect with an API key from the API keys
page. They get two tools: list what the key can read, and read it. How to use has an AI assistants
part with the address and ready lines. **Why.** The owner picked "Yes, read-only first" (2 Dec).

**Before → after.** Before: a program had to call each endpoint itself. After: an assistant finds
the endpoints and reads them on its own, and every read is a GET through `/hooks/api/`, so the
key's sections, addresses, requests per minute, the role's permissions and the key's Requests all
apply. Nothing can change through it, even with a read-and-write key.

```mermaid
flowchart LR
  A[AI app] -->|POST /hooks/api/mcp + key| D[AI door]
  D -->|list_endpoints| L[GET routes of the key's sections]
  D -->|read| G[GET /hooks/api/... with the same key]
  G --> C[Key checks, rate, permission, Requests]
```

**Impact.** Core HTTP: the key checks became one gate shared by both doors; module id `mcp` is
kept. IAM: `verify` with no section skips that check and answers the key's sections. Developer:
`jsonSchema` exported for a section's fields. No table, setting, binding or dependency.

**Checked.** core-http AI door tests (greeting, versions, 202, 405, 401 row, lists by section,
reads with query, 403 said, cut answer, bad paths, no write), the IAM key test (a section-limited
key lists only its sections and its read elsewhere is refused), the screens API key test, then
`pnpm verify`. Phone tests P1159-P1160. Not checked: a real assistant against his live portal.
