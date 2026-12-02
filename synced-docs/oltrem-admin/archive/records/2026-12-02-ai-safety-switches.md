---
title: "AI apps: personal details hidden, Stop all AI, keys that pause themselves, MCP 2026-07-28 (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-http/src/mcp.ts; packages/core-http/src/app.ts; modules/iam/src/keys.ts; modules/iam/src/todo.ts; packages/screens/src/access.tsx]
---

# AI apps: personal details hidden, Stop all AI, keys that pause themselves, MCP 2026-07-28

**Changed.** Phases 3 to 6 of the AI plan. Emails, phones and addresses reach an AI app masked
(`a•••@example.com`, `••• 67`) unless its key ticks "AI apps may see personal details"; the guide
tells the app so. A change sent through the AI door carries an Idempotency-Key made from the
message, so a resent one runs once. API keys has one **Stop all AI** switch (the Owner's
`iam.ai_off` setting): every AI app is refused, other programs keep working. A key an AI app gets
refused with 10 times in 10 minutes pauses itself, with an audit row, and Needs you names it until
someone resumes it. The door also answers the 2026-07-28 protocol: `server/discover`, a version in
each request, `resultType` and cache hints, -32022 for a version it does not speak.
**Why.** The owner's "begin next phases" on the plan "Connect AI assistants to Oltrem".

```mermaid
flowchart LR
  A[AI app] --> D{Stop all AI?}
  D -- on --> R[Refused]
  D -- off --> K{Key checks}
  K -- refused --> S[Strike: 10 in 10 min pauses the key, Needs you]
  K -- ok --> M[Answer, contact fields masked unless allowed]
```

**Impact.** core-http, IAM, screens. One new setting row type (`iam.ai_off`); `ai = 2` in the
existing column; no table, migration, secret, binding or dependency.

**Checked.** `pnpm verify`; tests in core-http `mcp.test.ts`, IAM `keys.test.ts`, screens
`api-keys.test.ts`. Phone tests P1281.
