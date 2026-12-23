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

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-visual-run-6.md):

| # | Open | You should see |
|---|---|---|
| P3670 | Settings, Client portals, after a release run | Every client, the worst first with why; tap one for its checks and limits, or a red or amber figure at the top for only those |
| P3671 | Client portals, a client, Open its Status | That client's own Status page in a new tab |
| P3672 | Client portals, Settings, switch off, then on | The page says it is off; back on, the list returns |
| P3673 | Client portals, the bottom | Errors in the last 7 days, each once with its portals; tap a portal for its Alerts |
| P3690 | Audit log, tap anywhere on a person's line of the map, then an hour over it | Only that person's entries in that hour, underlined |
| P3691 | Audit log, a setting's change, Put back | The old value is back, with an entry of its own |
| P3692 | Audit log, press an entry; then the arrows at the top, a dot on the day's line, Copy for support | It opens over the list in the colour of what it was, the list where you left it; each press shows another entry; the copy pastes every fact |
| P3760 | Sign in as a Viewer, open Users, then your own name | It opens; the sidebar says Viewer |
| P3761 | Users and access, Requests, Start; Keep the ones in use, Keep on your own row, Finish | Unused roles first; your row offers Keep alone; one Owner can finish |
| P3762 | A privacy request for a copy: Open their copy, before and after I know them | First only the check; then a page to print or save as a PDF, and Data file beside it |
| P4620 | Settings, Set up your business; pick a kind, See it | One column, buttons at the foot; the portal with that kind's menu |
| P4640 | Servers, a server, Settings, Who can use this server: Add a person, pick View; then Only chosen people | The person sees the server and its logs, no Terminal or buttons; someone not chosen no longer sees it in the list |
| P4641 | Change the same person to Full control, run as an account without sudo; they open the Terminal | It says that account; `whoami` answers it; you get a notice of the change |
| P4642 | Servers, a server, Databases, New database: a name, Create | Its login once, with Copy; closing the box empties it; the list has the new one |
| P4643 | Press that database, Back up now; then New password twice | "Backed up" with the time on its row; a new login once, the old password stops working |
| P4644 | The same page: Back up every night; then Redis, Install | The switch says it is on; the install runs, then says On this server |
