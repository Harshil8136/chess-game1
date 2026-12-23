---
title: "Phone tests owed: Backups and System status"
status: living
owner: vendor
last_verified: 2026-11-15
sources: [docs/phone-tests.md, which held the older lines until 2026-11-15; the records each line links]
---

# Phone tests owed: Backups and System status

> **In plain words.** The phone tests owed on backups and the System pages (status, jobs, alerts,
> the Audit log). [Phone tests owed](phone-tests.md) says how to run them.

Before 19 November, and 25 and 26 November: [the archived list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-system.md); 19 to 24
November: [the second](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-system-2.md); the Scheduled jobs panes and notes
of 26 November and 1 December, and the Servers rows of 11 December: [the third](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-system-3.md);
servers and checks owed since 11 December, releases, checks and jobs of 21 December, Status rows P2341 to
P2347: [the fourth](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-system-4.md); the Status page, the Servers and Claude
sessions rows of 11 December System round 25, the motion kit
and look faults run 1 of 21 December: [the fifth](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-system-5.md).
The CRM's: [their list](phone-tests-crm.md).

## Owed

From [using it](../modules/backup/docs/using-it.md#testing-a-copy):

From [README](../modules/github/README.md):

| # | Open | You should see |
|---|---|---|
| P4765 | Status, Deployments, on the test portal; Take back, then Keep it | It names the last release and says what happens; nothing changes |

From [README](../packages/core-health/docs/declaring-a-check.md#running-the-checks):

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-visual-run-6.md):

| # | Open | You should see |
|---|---|---|
| P4690 | Databases: Copy backups to the portal, then Back up all now; Download a copy | "Copies in the portal" lists each database within a minute; the file opens with `pg_restore -l` |
| P4645 | Servers, a server, Settings, AI apps: let a key in, Look and act; ask that app to restart a container | Approvals names the container and the server; your yes runs it once |
| P4766 | Status, Usage, Storage | A meter each for Main, Email and AI database, all of 500 MB |
| P4735 | Alerts, an open one; then the same line on Home's Needs you | What happened, what to do, a button to the page it is done on; a failed check also has Check again |
| P4790 | Servers, a server, Security: Add account with your key; Change, Lock, then Unlock it | It signs in over SSH with the key; not while locked |
| P4791 | Same page, Ports: Open a port, then Close it | The list and what a browser reaches agree; closing the last SSH rule is refused |
