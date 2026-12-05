---
title: "API keys: money hidden, API calls hidden too, delete with a yes, run, one clear card"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/iam/src/keys.ts, modules/iam/src/key-powers.ts, packages/core-http/src/app.ts, packages/core-http/src/mcp.ts, packages/screens/src/api-keys.tsx]
---

# API keys: money hidden, API calls hidden too, delete with a yes, run, one clear card

**Changed.** Batch B (the owner, 2026-12-05: "conditional based on AI connector and API if it can
access money figures and other sensitive type data"). AI apps no longer see money figures
(amounts, totals, prices, pay, balances) unless the key ticks See money figures; more personal
fields are masked (bank and card numbers, national ids, LinkedIn). Hide them in API calls too gives
a program using the key directly the same hiding. Two new elevated permissions: Delete with a yes
(a delete in a section at Manage waits under Approvals; the CRM bin's erase never) and Run
automations (automations and jobs start without a yes). The card "AI apps and powers" is now
"Permissions and safeguards", in four groups: AI access, Data visibility, Safeguards, Elevated
permissions; the Overview's facts say the same in one Data visibility row.

| | Before | Now |
|---|---|---|
| Money | shown to every AI app | hidden until ticked |
| Direct API calls | never masked | masked when the key asks |
| Deletes | only where Manage people opens users | also any Manage section, each with a yes |
| Automations | every run waited when marked "asks first" | may start at once with Run automations |

**Cost.** No new table, column, job or KV: the two choices live in the `guard` JSON (0120), the
powers in `powers` bits 8 and 16. Masking runs only on a key that hides something.

**Checked.** `pnpm verify` (summary in the commit); tests in core-http (money, API hiding, delete
held and approved, bin refused, run), iam (fields, loosening refused, powers kept) and screens
(groups, form); phone tests P1466-P1470. Not checked: the live portal after the fleet deploys.
