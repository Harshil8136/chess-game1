---
title: "AI apps: ready-made actions, a tool for each job (2026-12-03)"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-module/src/module.ts; packages/core-http/src/mcp.ts; templates/client/src/mail-guides.ts]
---

# AI apps: ready-made actions

**Changed.** A module's AI guide can now name up to eight actions, each one of its own routes.
The AI door offers each action the key may use as a tool of its own (`send_email`,
`start_campaign`, `invite_person`, `add_task`, `check_services` and others), with that route's
fields, beside the general `read` and `change`. An action goes through the same checks: the key's
sections and levels, never-for-AI routes, a yes under Approvals or the person's own yes, one
change per message. The guide lists them. Email, campaigns, tasks, customers, bookings, access,
people and outside services have actions.
**Why.** The owner's card pick of 2026-12-02: AI apps act in one step, with fewer wrong calls.

```mermaid
flowchart LR
  T[send_email tool] --> E{Key may use the route?}
  E -- no --> X[Not offered]
  E -- yes --> C[Same checks as change]
  C --> R[/hooks/api/email/write]
```

**Impact.** core-module (`AiAction`, checked at definition), core-http, six modules' guides, the
client template's mail guides. No table, secret, binding or dependency.

**Checked.** `pnpm verify`; tests in core-module `module.test.ts`, core-http `mcp.test.ts`,
template `mail-guides.test.ts`. Phone test P1310.

**Then: what changed.** `what_changed` gives an app the changes in its key's sections since the
`next` it kept (core-audit `changesAfter`, by seq, a bounded window, no IP or device), so it
reacts without reading every list again. Tests: core-audit `feed.test.ts`. Phone test P1311.
