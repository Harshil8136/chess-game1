---
title: "Audit log: own entries for everyone, a section's for its managers"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-audit/src/module.ts, packages/screens/src/screens.tsx, templates/client/src/index.ts]
---

# Audit log: own entries for everyone, a section's for its managers

**Changed.** The Audit log page now answers everyone. With `audit.read`, nothing changes. Without
it, the page lists the person's own entries ("Only yours") with the same search, chips, chart and
opened rows, and Section offers only the sections they manage: picking one lists everyone's
entries there, across the company (the rows carry no location), without where people were:
address, network, city, browser words and sign-in are left off, and cannot be searched for. Each
such reading is itself kept, as a reader of the whole log's is. A manager is whoever holds one of that section's admin permissions anywhere
(`manages`, wired in the client template). Access's own rows (everyone's sign-ins) and the log's
are never a manager's: they stay with `audit.read`. Export and Tamper check stay with the log's
readers.

**Why.** The owner picked "Own, section, everything" on 2 December.

**Before → after.** Without `audit.read`, a refusal → own entries, and a managed section's.

```mermaid
flowchart LR
  A[Audit log page] --> B{audit.read?}
  B -- yes --> C[/entries: everything/]
  B -- no --> D[/mine: own rows + the sections managed/]
  D -- a managed section picked --> E[/section: everyone's in it/]
```

**Checked.** An access review asked for the reading to be kept and for where people were to be
left off; both done. Module tests (own rows only; a manager's section without places; Access refused; a
non-manager refused), the client page test for a staff member; `pnpm verify`. Phone test P1266.
Not checked: the live portal.
