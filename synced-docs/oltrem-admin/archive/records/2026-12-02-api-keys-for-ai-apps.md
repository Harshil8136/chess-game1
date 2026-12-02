---
title: "API keys made for an AI app, with writes and History from the audit log (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/ai-apps.tsx; packages/screens/src/api-keys.tsx; packages/core-http/src/mcp.ts; modules/iam/src/keys.ts; packages/core-audit/src/audit.ts]
---

# API keys made for an AI app

**Changed.** Making a key starts with "What will use it?": a tile an app with its logo (Claude,
ChatGPT, Gemini, Cursor, VS Code, Windsurf, n8n, Zapier, your own program, other AI app). Right
under the new secret the page shows that app's steps with the key inside (Cursor's one-press
install link, Claude's connector fields, a terminal line for the others). The AI door may now
change things in sections the key holds at Edit or Manage, never deleting and never people or
access, and its tools fit the app (ChatGPT's search and fetch, Gemini's plainer schemas). The
key's History reads the Audit log's own rows: every call, calls from AI apps, refused, changes to
the key, a column a day, each row opening to where and how. **Why.** The owner (2 Dec): "USE
LOGOS", an AI model choice per key, "EASY TO SETUP", and History "sync with audit log... dont
create duplicate tables".

**Before → after.** Before: one generic key, read-only AI door, History a short list from IAM.
After:

```mermaid
flowchart LR
  P[Pick the app] --> M[Make the key, app kept]
  M --> S[Its setup steps with the key]
  S --> A[AI app] -->|read or change| D[AI door]
  D -->|via ai, same key checks| L[(Audit log rows)]
  L --> H[Key History by key and target]
```

**Impact.** IAM: column `app` (migration `0106`, additive), `verify` answers levels, app and read
only. Core HTTP: `KeyIdentity`; the door's inner calls keep the caller's place and say `via: 'ai'`.
Audit: `kind` `ai`, and `keys` counts AI calls too; the Audit log has an AI apps filter and a row
names the app. Screens: `ai-apps.tsx` (Simple Icons marks, CC0; ChatGPT a plain icon). No new
table, setting, binding or dependency.

**Checked.** core-http AI door tests (tools by key, writes only where allowed, DELETE and people
refused, ChatGPT and Gemini shapes), the IAM key test (app kept, changed, refused, told to the
door), the audit list test (`ai`), the screens API key test (tiles, Cursor link carrying the key,
History from the log and its filters), then `pnpm verify`. Phone tests P1230-P1234. Not checked: a
real assistant against his live portal.
