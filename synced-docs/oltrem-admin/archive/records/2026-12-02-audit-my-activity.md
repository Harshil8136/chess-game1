---
title: "Audit log: everyone sees what they did"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-audit/src/module.ts, packages/screens/src/access.tsx]
---

# Audit log: everyone sees what they did

**Changed.** My access has a new part, What you did: the person's own Audit log entries of the
last 30 days, opened like any row of the log. It reads `GET /api/audit/mine`, which every account
may call (`audit.self`) and which answers only rows the reader made, whatever filter is asked.

**Why.** The owner asked for the Audit log to be rebuilt "access wise". The first step of the
recommended split (own activity for everyone, a section's rows for its managers, the whole log for
`audit.read`) needs no new right and shows nobody anything that is not their own.

**Before → after.** Without `audit.read`, a person saw none of their history → their own 30 days.

**Not done.** A section's rows for its managers waits on the owner's pick of who sees what.

**Checked.** A module test (only the reader's rows, a filter for someone else ignored, codes in
words), the client page test for a staff member; `pnpm verify`. Phone test P1266. Not checked: a
local screenshot, since the local portal had no company yet.
