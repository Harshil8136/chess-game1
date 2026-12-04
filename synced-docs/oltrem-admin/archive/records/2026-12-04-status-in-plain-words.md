---
title: "System pages in plain words, without commands"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/core-health/src/budgets.ts, packages/core-health/src/health.ts, modules/jobs/src/module.ts, packages/screens/src/pages.tsx, packages/screens/src/backups.tsx]
---

# System pages in plain words, without commands

**Changed.** The owner (2026-12-04): "What else shall we work on and havent touched in long
time?", then "take a different approach". A crawl of all 39 staff pages on a phone found the
layout clean; what read as code was on System:

| | Before | Now |
|---|---|---|
| Budgets not measured | eleven ids (`d1.rows_read`, ...): `KIT_OPS_TOKEN is not set` | "11 budgets could not be measured: the portal's Cloudflare key (KIT_OPS_TOKEN) is not set"; three or fewer by their labels |
| Jobs late, failed or paused | "late (the tick may have stopped)" and every job id | "late, so the scheduler may have stopped" and the jobs' names, four, then "and N more" |
| A check's row | its id under the message; a passing one titled by its id | its summary (`/api/health/checks` now hands it in); the id only for a gone check |
| Backups: account or database not named | "run npm run deploy again" | where to find the id in Cloudflare, and a button to that setting |
| Deployments' line | "from a computer (npm run deploy)" | "from a computer" |

Left: the backup key still needs the age tool on a computer once; the restore drill too.

**Checked.** `pnpm verify` (summary in the commit); screenshots of Status, Backups and Settings at
1440 px. New tests: summaries on the checks, the settings buttons. Not checked: a live portal
(P1361-P1362).
