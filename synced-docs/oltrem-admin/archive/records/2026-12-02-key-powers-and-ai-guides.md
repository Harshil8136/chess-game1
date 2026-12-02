---
title: "API keys: people and keys locked until a power is ticked; AI guides for mail, people and access (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [modules/iam/src/key-powers.ts; modules/iam/src/compile.ts; modules/iam/src/keys.ts; packages/core-http/src/app.ts; templates/client/src/mail-guides.ts]
---

# API keys: people and keys locked until a power is ticked; AI guides

**Changed.** Every API key now has three powers, all off by default: Manage people (invite,
change and remove people and their access), Manage API keys (make, change and revoke keys) and
Send without asking (AI apps send email and campaigns without a yes under Approvals). Without
them, a key can never change people or keys, as before. With one, the key's account gets those
permissions at its role's place, still under the grant rules: never above its own role, never the
Owner role, and a key gives only the powers it has. AI apps now get clear guides for Email
(send, templates, lists, reviewing the services that send), Campaigns (run and follow one), Mail,
Users and Access, and the door tells each app what its key has unlocked.
**Why.** The owner's ask: clear instructions for AI models, people and keys locked by default and
unlocked per key for a client who sets the portal up once and runs it on one key; his card pick
"Per key, off by default" for sending without a yes.

```mermaid
flowchart LR
  K[API key call] --> P{Power ticked?}
  P -- no --> L[People and keys: refused]
  P -- yes --> G[Grant rules: never above its role, never Owner]
  G --> D[Done, in the audit log]
```

**Impact.** IAM (migration 0109 adds `iam_api_keys.powers`), core-http, screens, the client
template. No table, secret, binding or dependency.

**Checked.** `pnpm verify`; tests in IAM `keys.test.ts`, core-http `mcp.test.ts`, screens
`api-keys.test.ts`, template `mail-guides.test.ts`. Phone test P1283.
