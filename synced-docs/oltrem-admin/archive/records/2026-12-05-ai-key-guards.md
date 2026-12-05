---
title: "API keys get safety guards: ask before every change, money asks, records a day, no downloads, a daily email"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/iam/src/keys.ts, modules/iam/migrations/0120_iam_api_key_guard.sql, packages/core-http/src/app.ts, packages/core-http/src/mcp.ts, packages/screens/src/api-keys.tsx]
---

# API keys get safety guards: ask before every change, money asks, records a day, no downloads, a daily email

**Changed.** The owner picked batch A (2026-12-05) after asking what more AI keys should be held
to. Each key now has four guards in one new column (`guard`, migration 0120): Ask before every
change, Block downloads, Records read a day, and Email me what it did. An AI app's changes to
invoices, quotes and expenses always wait for a yes. An AI app's sign-in unused for 30 days pauses
itself. **Why.** The open risks were data leaving in bulk, money changed without a person, and not
seeing what an AI did.

| | Before | Now |
|---|---|---|
| Changes | only email, campaigns and "asks first" routes waited | any key can make every change wait; money always waits for AI apps |
| Reading | masking only, no cap | a records-a-day cap (2,000 for sign-ins) and a no-downloads switch |
| Seeing | the key's History, if you looked | an optional daily email of its changes |
| Old sign-ins | listed after 90 days unused | paused after 30, never deleted |

**Cost.** No new table, job, KV or setting: the daily work runs in `iam.tidy`; a read is counted
(one D1 write, after the answer) only for a key with a cap; the email goes only on days with
changes. A key may tighten guards, never loosen them, so an AI app cannot lift its own wait.

**Checked.** `pnpm verify` (summary in the commit); tests for each guard in iam, the door and the
keyed routes, the screens form; phone tests P1425-P1429. Not checked: the live portal after the
fleet deploys.
