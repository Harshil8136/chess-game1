---
title: "AI apps: changes that wait for a yes, Oltrem Mail opened, sign-in leftovers (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-http/src/mcp.ts; packages/core-http/src/app.ts; modules/approvals/src/approvals.ts; modules/iam/src/keys.ts; packages/screens/src/api-keys.tsx]
---

# AI apps: changes that wait for a yes, Oltrem Mail opened, sign-in leftovers

**Changed.** With Approvals on, an AI change marked "asks first" no longer runs on the app's own
yes: it is filed under Approvals as the key's account, at the key's place, with the exact call.
A person approves it there; the app sends it again with the request's id, and it runs once, only
if the call is the same and the yes is under 23 hours old. Email and campaigns are open to AI apps
this way: reads as before, every change waits for a yes, Mail setup (senders, domains, providers,
the do-not-mail list) never. Without Approvals they only read. Browser apps may register and trade
their code from their own address (CORS). An Allow whose app never traded its code stops counting
toward the 20 keys after 10 minutes. A refused AI sign-in names its key, so its row shows on the
key and the self-pause counts it.
**Why.** The owner's "begin next phases" and "I approve all best options"; his rule that AI reads
and changes only with an authorized API key holds: the change runs as the key, after its checks.

```mermaid
flowchart LR
  A[AI app: change] --> H{Asks first or email?}
  H -- no --> K[Runs as the key]
  H -- yes --> Q[Filed under Approvals]
  Q --> P[A person approves]
  P --> R[App resends with the id]
  R --> C{Same call, under 23 h?}
  C -- yes --> K
  C -- no --> X[Refused, says why]
```

**Impact.** core-http, approvals, IAM, screens, the client template. No table, migration, secret,
binding or dependency.

**Checked.** `pnpm verify`; tests in core-http `mcp.test.ts`, approvals `approvals.test.ts`, IAM
`app-sign-in.test.ts`. Phone test P1282.
