---
title: "A new client's first portal installed by the fleet; the backup key made on the portal"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/cli/src/fleet-install.ts, packages/cli/src/fleet.ts, modules/backup/src/backup.ts, packages/screens/src/backups.tsx, packages/core-crypto/src/age.ts]
---

# A new client's first portal installed by the fleet; the backup key made on the portal

**Changed.** The owner added a client account and its first deploy failed: the kit had been
connected to Workers Builds inside the client's account, whose default deploy cannot run
(`wrangler: not found`), and the account had no card, so R2 and Zero Trust were off. He chose
(2026-12-04) "the update run installs it" and gave the fleet key the rights for doors and the
portal's own key. A line in `OLTREM_FLEET_NEW` now makes the fleet install that account's first
portal; the backup key pair is made by the portal when the Vendor presses Download the backup key.
**Why.** His rule: no command line for him, and no private key passing through a build.

**Before → after.**

| | Before | After |
|---|---|---|
| A new client | `npm run deploy` on a computer | a line in `OLTREM_FLEET_NEW`, then Retry |
| Backup key | made by the deploy, a required secret | made on Backups, kept in `oltrem_meta`; the secret optional |

**Checked.** `pnpm verify` green before the push; 15 new fleet-install tests, the key route and
screen tests; Home and Backups pins up one query each (the key read from the database while no
secret is set). Not checked: a real install, which waits for the client's card and the key's
rights. Phone tests P1405-P1406.
