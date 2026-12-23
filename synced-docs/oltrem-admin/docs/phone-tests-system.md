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

| # | Open | You should see |
|---|---|---|
| P4440 | Backups, once a copy exists: Test a copy, choose your key file, Test the copy | "It opened", with its tables and rows; closed, the page says when |

From [README](../modules/github/README.md):

| # | Open | You should see |
|---|---|---|
| P4600 | Status, Deployments; press a square | Live since when; that release, how it ended and what is new in it |
| P4601 | Status, Connections; Check all | Failing ones first with a key box; every one asked |

From [README](../packages/core-health/docs/declaring-a-check.md#running-the-checks):

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-visual-run-6.md):

| # | Open | You should see |
|---|---|---|
| P3690 | Audit log, tap anywhere on a person's line of the map, then an hour over it | Only that person's entries in that hour, underlined |
| P3691 | Audit log, a setting's change, Put back | The old value is back, with an entry of its own |
| P3692 | Audit log, press an entry; then the arrows at the top, a dot on the day's line, Copy for support | It opens over the list in the colour of what it was, the list where you left it; each press shows another entry; the copy pastes every fact |
| P3760 | Sign in as a Viewer, open Users, then your own name | It opens; the sidebar says Viewer |
| P3761 | Users and access, Requests, Start; Keep the ones in use, Keep on your own row, Finish | Unused roles first; your row offers Keep alone; one Owner can finish |
| P3762 | A privacy request for a copy: Open their copy, before and after I know them | First only the check; then a page to print or save as a PDF, and Data file beside it |
| P4620 | Settings, Set up your business; pick a kind, See it | One column, buttons at the foot; the portal with that kind's menu |
| P4640 | Servers, a server, Settings, Who can use this server: Add a person, pick View; then Only chosen people | They see the server and its logs, no Terminal or buttons; others do not see it |
| P4641 | Change the same person to Full control, run as an account without sudo; they open the Terminal | `whoami` says that account; a notice comes |
| P4642 | Servers, a server, Databases, New database: a name, Create | Its login once, with Copy; the list has it |
| P4643 | Press that database, Back up now; New password; then Back up every night | "Backed up" with the time; a new login once; the switch is on |
| P4690 | Databases: Copy backups to the portal, then Back up all now; Download a copy | "Copies in the portal" lists each database within a minute; the file opens with `pg_restore -l` |
| P4645 | Servers, a server, Settings, AI apps: let a key in, Look and act; ask that app to restart a container | Approvals names the container and the server; your yes runs it once |
| P4695 | Status, Usage, Storage | A meter each for Main, Email and AI database, all of 500 MB |
