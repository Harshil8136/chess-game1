---
title: "Phone tests owed: Backups and System status: owed before 2026-11-19"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-system.md, which held these lines until 2026-12-03]
---

# Phone tests owed: Backups and System status: owed before 2026-11-19

> **In plain words.** The phone tests of changes made before 2026-11-19, moved here from
> [the living list](../../docs/phone-tests-system.md) on 2026-12-03 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-12-quiet-portal.md):

| # | Open | You should see |
|---|---|---|
| P150 | Settings, Modules, as the Vendor: switch **Nightly backup**, **Restore drill reminder** and **Daily seal** off and save | Saved; System status lists no backup or seal checks and no backup alert comes back; "Make a copy now" still works |

From [record](../records/2026-11-14-quiet-off-and-switches.md):

| # | Open | You should see |
|---|---|---|
| P201 | Nightly backup off, then Home | Last backup reads Off, last, not counted; Get started has Hide |

From [record](../records/2026-11-14-backups-complete.md):

| # | Open | You should see |
|---|---|---|
| P227 | Nightly backup off, no copy yet: Home | Get started says Switch on backups, opening Backups; no Make it now, no drill step |
| P228 | Backups | Database and Files as ticked rows, one Back up now; anything missing listed with its fix |
| P229 | Backups: Database ticked, Back up now | Steps tick themselves every 5 s; the run ends "checksum matches what was sent" |
| P230 | Backups: tick Files, Back up now, twice | "Copying files: N checked"; the second run copies only new files |
| P231 | Backups: untick both, Back up now | Refused: Tick Database, Files or both |

From [record](../records/2026-11-15-backup-alerts-and-budgets-at-midnight.md):

| # | Open | You should see |
|---|---|---|
| P232 | System status between 00:00 and 01:00 UTC (7 to 8 PM in Toronto) | Each daily budget's note says a new day began and its first figure comes within the hour; State OK; no Needs a look for the budgets |
| P233 | Backups: Back up now with Database ticked, then Alerts once it ends ok | The "Error in flow backup.export" alert is resolved (the other backup alert closes itself after a day) |

From [record](../records/2026-11-15-review-team-cpu-and-first-run.md):

| # | Open | You should see |
|---|---|---|
| P248 | System status on the live portal | Requests Cloudflare stopped today reads 0, and neither CPU row makes State Failing |
| P250 | System status: Worker CPU time per request, 95th percentile | Its figure alone, with a note about the first requests after a quiet spell |
