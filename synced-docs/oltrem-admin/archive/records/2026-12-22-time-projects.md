---
title: "Time clock entries name a CRM project"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [modules/timeclock, modules/crm/src/project-picks.ts, templates/client/src/time-projects.ts]
---

# Time clock entries name a CRM project

**Changed.** A stretch may name an open CRM project; the list, its page and the CSV show it, and
one read sums a project's logged and billable minutes (migration `0205`).
**Why.** So the CRM can show hours logged of hours quoted without storing hours twice.
**Before → after.** Hours had no project. Now optional, while the CRM is on.
**Checked.** Module, client and CLI tests; phone tests P3150-P3152 not run on a phone. The CRM
does not draw the hours yet.
