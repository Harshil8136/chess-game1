---
title: "The Audit log page, redesigned: folded stories, a lane for problems, counts without counting"
status: record
owner: vendor
last_verified: 2026-12-16
sources: [audit redesign thread 3]
---

# The Audit log page, redesigned

**Changed.** The page reads one folded page (`group=1`) and the day counts; it draws a coloured
header with a share bar, a stacked chart (31 bars at most, a week a bar over 90 days, from the
first entry), a problems lane (refused red, failed amber, the code chip carrying the permission),
stories that fold ("48 times, every 30 min, since 14 Dec, 08:00", rows on open), and a side panel
(a sheet on a phone). Download is one menu, shown only with `audit.export`. The seal icon shows
only while the Daily seal part is on. A filtered view lists rows as before and takes its header
and chart from `only=counts`. **Why.** The owner's picks of 16 Dec; no page counts rows of the log.

```mermaid
flowchart LR
  subgraph Before
    A1[page] -->|count=1| B1[(audit rows: COUNT per day, per signal)]
    A1 --> C1[2,000 rows]
  end
  subgraph After
    A2[page] -->|group=1| B2[(singles + fold rows: 3 queries, 120 rows)]
    A2 --> C2[(day table, cached 60 s)]
    A2 -->|filtered| D2[rows, no count + only=counts]
  end
```

**Sizes.** /ui/audit.js and /ui/audit.css load only on this page; app.css did not grow.
**Checked.** Tests, `pnpm verify`. Not checked: a phone, the three dark modes by eye.
**Left.** Previous-period outline, Changes and Money views, density switch, "N new" pill,
Copy JSON, scroll-loading older entries.
