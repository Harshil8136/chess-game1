---
title: "The owner's monthly report: an optional email once a month"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/analytics/src/module.ts, modules/backup/src/backup.ts, modules/iam/src/module.ts, packages/core-config/migrations/0125_parts_monthly_off.sql]
---

# The owner's monthly report: an optional email once a month

**Changed.** A job, `analytics.monthly`, emails each Owner on the 1st (from 01:00 UTC) the last
calendar month against the month before: what the portal watched and fixed (Alerts), what was
backed up, who has access, and the usual money, steps and website lines. It is the Monday
summary's code with a month for its period, so it uses the same `send`, Owners, lines and stop
line. Backups and Access each gained a Reports section (`summary: true`): copies made and failed,
restore drills passed, days since one passed; people who can sign in, added and switched off, API
keys in use. It is an extra, Monthly report, under Reports on the Features page, and starts off
(the owner's rule); migration 0125 adds it, off, to a saved list.

```mermaid
flowchart LR
  T[Daily tick] --> C{Monthly report on?}
  C -- no --> N[nothing runs]
  C -- yes --> D{Last month already sent?}
  D -- yes --> R[one read, stop]
  D -- no --> S[Count the month, read each section as the Owner]
  S -- empty month --> M[marked, nothing sent]
  S -- activity --> E[One email per Owner, keyed month and Owner]
```

**Why.** The roadmap's second item: an owner who does not open the portal still hears, once a
month, that it was watching, backing up and keeping access in order.

**Cost.** No new table, binding or variable; the sent marker is a row in `oltrem_meta`. A day it
is not due costs one read; a due day reads each section once for the company.

**Checked.** Tests for the months (year turn, February), the 1st before 01:00, once per month,
a failed send made up the next day, the empty month, the sections' figures; the two new sections;
the switch and migration 0125. Phone tests P1505-P1507. Not checked: a real email.
