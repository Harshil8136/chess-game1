---
title: "A key's head led by its app's logo; standard status words"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/screens/src/access.tsx, packages/screens/src/api-keys.tsx, packages/screens/src/ai-apps.tsx, packages/screens/src/layout.tsx]
---

# A key's head led by its app's logo; standard status words

**Changed.** The owner (2026-12-04), of a key's page on a computer: the facts row "feels
completely off place ... wasting much space, APP Gemini part looks weird", "use enlarged logo
there and at many place", then "use professional terminology like Status: Works should be
Status: Active ... and other terms too!".

| | Before | Now |
|---|---|---|
| A key's head | five plain cells: Status, App (a small logo), Role, Last used, Made | the app's mark, large (52 px, `AiAppLogo large`), before the key's name, the app's name beside it when it differs; four facts on their tiles, as a person's: Status, Role, Last used, Made |
| The Allow an AI app page and the keys list | the 40 px and 28 px marks | 52 px on Allow, 40 px on each key's row |
| A head with no tabs | dropped `lead` | shows it (a person's avatar too) |

The status words, everywhere they show:

| Was | Now |
|---|---|
| Works, Working (keys, connections, data sources, checks) | Active (keys, grants), Healthy (connections, sources, checks) |
| Ended, Not started, In force | Expired, Scheduled, Active |
| Waiting (approvals, time off, expenses, deliveries, grants) | Pending; a queue's Waiting is Queued |
| Needs a look, Stops it, Not known yet | Warning, Blocking, Unknown (a job filter: Needs attention) |
| Not answering, Trying again, On the way | Unreachable, Retrying, Sending |
| Went through, Fixed (alerts), Fixed (time entries) | Succeeded, Resolved, Corrected |
| Held back, Late, Sleeping | On hold, Overdue, Idle |
| To be paid, Waiting for the customer, To collect, To confirm | Unpaid, Awaiting response, Return due, Unconfirmed |
| On, Off, Switched off, Not set up, Ended by hand | Enabled, Disabled, Disabled, Not configured, Revoked |

**Checked.** `pnpm verify` (summary in the commit); screenshots of a key's page at 1843 px dark and
390 px light, the keys list at 1843 px. Tests: the large mark before the title, the Role tile, the
new words where tests named the old. Not checked: a live portal (P1378, P1379).
