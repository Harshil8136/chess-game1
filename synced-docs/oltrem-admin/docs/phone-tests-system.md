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

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-restore-from-a-backup.md):

| # | Open | You should see |
|---|---|---|
| P3750 | Backups, Restore, as an Owner; pick a moment an hour ago, Show what it undoes | How far back it goes, what is undone and what is kept; nothing has changed yet |
| P3751 | The same as someone who is no Owner | No Restore section |
| P3752 | Your own portal: add a task, restore to before it, then Undo | The task is gone and every check passed; after Undo it is back |

From [README](../packages/core-health/docs/declaring-a-check.md#running-the-checks):

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-servers-security-tab.md):

| # | Open | You should see |
|---|---|---|
| P3296 | A 2.3 server, Security | What needs action first; who can sign in, with key names |
| P3297 | There, Automatic security updates: Switch on | Asks, says Working, then On |
| P3298 | Add a key to an account; look again within 15 minutes | "New key" under Changes to access |
| P4206 | A server on the phone, each view | All five names fit, right under the head; warnings on Overview; its state amber when something is wrong; offline, apps read "Was running" |
| P4207 | A server that is offline; Settings on a live one | Its last figures in grey with their age, one band; Settings starts with one empty website and Add more |
| P4208 | A server still on the first agent: Move to the new agent, accept, run the line there | The page waits, then opens the same server with its history, now live |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-servers-disk-and-certificates.md):

| # | Open | You should see |
|---|---|---|
| P3299 | A 2.4 server, Overview, Disk: Look | Within three minutes, the largest folders and files |
| P3300 | A server with certbot: Renew certificates | Working, then renewed or "Nothing was due" |

From [README](../modules/jobs/README.md#the-pages):

| # | Open | You should see |
|---|---|---|
| P2951 | Scheduled jobs, a five-minute job with nothing to do | "in 6 h, or when work comes", never a bare "in 6 h" |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-visual-run-6.md):

| # | Open | You should see |
|---|---|---|
| P3230 | Tasks, then tick one | No bar above the list; ticking shows one at the foot of the screen with the count and Mark done, and the list does not move |
| P3231 | Home, Needs you | No "Invalid input" items |
| P3232 | Settings, Time, Overtime | "No daily limit, over 44 hours a week", no brackets or quotes |
| P3233 | Forms, Create form; Lists, Create list | The name once, at the top |
| P3283 | Website forms with none made; press Ask for a visit, untick Address, Create the form | The preview changes at each press; the code opens with Copy the code |
| P3284 | An answer | What they sent, New, Open, Done, Take it, Make a quote, Add a task; Send the reply or Keep it as a note |
| P3234 | Roles, New role; Reports, Services; Status | Section names are not smaller than the text under them |
| P3235 | Appearance, with no palette library | The palette's name, no greyed button |
| P3236 | Settings, System, the report for an AI | "Workers" or "Workers Paid", not "free plan" |
| P3670 | Settings, Client portals (your own portal, after a release run) | Every client on one line, the worst first with why; tap one for its checks and limits; tap a red or amber figure at the top for only those |
| P3671 | Client portals, a client, Open its Status | That client's own Status page in a new tab |
| P3672 | Client portals, Settings, switch off, then on | The page says it is off; back on, the list returns |
| P3690 | Audit log, tap a line of the map, then an hour | Only that person's entries of those hours |
| P3691 | Audit log, a setting's change, Put back | The old value is back, with an entry of its own |
| P3760 | Sign in as a Viewer, open Users, then your own name | The account opens, no refusal; the sidebar says Viewer |
| P3761 | Users and access, Access reviews, start one at the company; press Keep on your own row, then Keep everything left, then Close the review | Your row offers Keep alone; an API key shows by its name; the review closes with one Owner |
| P3762 | A privacy request: before the check, then after It is them, press Open their copy | First only Check who is asking; then a page with plain labels to print or save as a PDF, and Data file beside it |
