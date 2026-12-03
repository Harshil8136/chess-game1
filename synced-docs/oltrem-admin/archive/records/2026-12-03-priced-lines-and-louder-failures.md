---
title: 'Quote and invoice lines shared; three silent failures made loud'
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-module/src/money.ts, packages/core-ui/src/primitives/price-lines.tsx, modules/alerts/src/alerts.ts, modules/backup/src/backup.ts, modules/providers/src/registry.ts]
---

# Quote and invoice lines shared; three silent failures made loud

**Changed.** The third and fourth batches of the clean-up. Quotes and Invoices each checked
their lines (`pricedLines`, `@oltrem/core-module`) and drew the same Lines rows and read them
back (`PriceLines`, `priceLinesOf`, `@oltrem/core-ui`); one copy now. The rest of the two
stores differs table by table, so it stays as it is. A review for silent failures found three:

| Where | Before | After |
|---|---|---|
| Alert email | a failed send left the release job green | the run fails, so the jobs page shows it |
| A new portal's first backup | any refused start was swallowed and never tried again in that isolate | only "already started" is taken; anything else fails the run, tried next run |
| A key pasted again | a database error dropped the stored secrets and made a new webhook address | the save stops; only a credential that no longer opens (audited) is replaced |

**Left as it is.** A pause reason the jobs cannot read lets them run (`askPause`), as written on
purpose, so a settings hiccup never stops the backups.

**Checked.** `pnpm verify` (summary in the commit); tests: `pricedLines` refusals, the release
run failing on a refused send, the first copy failing on a refused start. Not checked: a live
portal.
