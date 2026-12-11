---
title: "Phone tests owed: Backups and System status: owed 19 to 24 November 2026"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [docs/phone-tests-system.md, which held these lines until 2026-12-11]
---

# Phone tests owed: Backups and System status: owed 19 to 24 November 2026

> **In plain words.** The phone tests of changes made from 19 to 24 November, moved here from
> [the living list](../../docs/phone-tests-system.md) on 2026-12-11 to give the documents room. They
> still run the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-22-lighter-database.md):

| # | Open | You should see |
|---|---|---|
| P348 | Settings, Company, Web addresses to watch: add `https://` and your website, Save; open Admin, System, Status after 15 minutes | A Web addresses row in Services says your site answers, state OK |
| P349 | Settings: add a second line, your website then ` \| ` and words that are not on its page; Status after two runs | The row fails, naming that address with "answered without" and the words, and an alert opens |
| P350 | System status, Email lane | An Email services row says your service answers and accepts its key, checked hourly |
| P351 | Audit log, Export, from a day more than 90 days ago (once the portal is that old) | The file still holds that day's rows |
| P352 | Settings: remove the line of P349, Save; System status after the next run | The Web addresses row is OK again and the alert closes |
| P353 | Privacy: open a request, Find their data | The audit part is titled "What they did in the portal, last 90 days" |

From [record](../records/2026-11-24-public-hooks-rest.md):

| # | Open | You should see |
|---|---|---|
| P510 | Open a shared file's link five times quickly | It opens every time |
| P511 | After the fleet key has Zone WAF Edit and the next push: Cloudflare, the portal's domain, Security, WAF, Rate limiting rules | One rule, `oltrem_hooks` |

From [record](../records/2026-11-24-company-time-zone.md):

| # | Open | You should see |
|---|---|---|
| P529 | Settings, Company: the title reads Company time zone; set America/Mexico_City. After 6 PM there, make an invoice due today | It is taken, not refused as past |

From [record](../records/2026-11-24-audit-log-remade-and-full-width.md):

| # | Open | You should see |
|---|---|---|
| P540 | Admin, System, Audit log | Rows read as sentences under Today, Yesterday and dates, at your own clock's times; the summary line says how many entries and refused |
| P541 | Audit log: type a person's name or a record's name in the search, press Enter | Only rows that mention it; the chips keep the search |
| P542 | Audit log: tap 7 days, then People, then Refused | Each narrows the list; the summary line's count changes with it |
| P544 | Sign in twice, then open the Audit log | Your sign-ins are one row with "2 times" |
| P545 | Users and access, Settings, on a computer | The Options card and the settings card each run the full width, every option with its words |
| P546 | Integrations, Email services, a provider's setup, on a computer | The key steps and the paste form side by side, filling the width; on a phone, one under the other |

From [record](../records/2026-11-24-layout-rules.md):

| # | Open | You should see |
|---|---|---|
| P547 | Users and access, Settings, on a computer, then on a phone | On a computer the setting cards sit side by side and fill the row, with no empty half; on a phone, one under another |
| P548 | Users and access, Roles, open a role with special permissions, on a computer | The permission cards fill the row in as many columns as fit; a module alone takes the whole row |

From [record](../records/2026-11-24-request-charts.md):

| # | Open | You should see |
|---|---|---|
| P560 | A day after the next deploy: System status, Requests | The day's requests and failures, a column an hour, and the slowest routes |

From [record](../records/2026-11-24-backup-second-copy.md):

| # | Open | You should see |
|---|---|---|
| P652 | Owner with a bucket joined under Files: Backups, A second copy outside Cloudflare, pick it, Save, Back up now | Saved; after the run, its row says a second copy was kept there and checked by size |

From [record](../records/2026-11-24-audit-log-colour.md):

| # | Open | You should see |
|---|---|---|
| P565 | Admin, System, Audit log | Each row's section shows as a coloured dot and name, the colour of its group in the sidebar; refused rows have a red edge |
| P566 | Sign out and in again, then open the Audit log | Your sign-in row names your browser in a few words, such as Chrome on Android |
| P575 | Audit log on a phone | No label or fact breaks onto a new line inside its words (Tamper check, Chrome on Windows, 4 times); a fact that does not fit moves down whole |
