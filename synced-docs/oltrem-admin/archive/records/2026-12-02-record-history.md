---
title: "Audit log: History on every record's page"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/screens.tsx]
---

# Audit log: History on every record's page

**Changed.** Phase 6 of the Audit log. Every record's page (a booking, a customer, a file, an
invoice: any module page at `/x/:id`) has a History button beside its title. It opens the Audit
log narrowed to that record (`target=<id>`) over 90 days, the time the log keeps in the database.
The frame adds it, so no module changed; a page that did not find its record (status 400 or more)
and a portal without the Audit log show none.

**Why.** The owner picked "Probes, alerts, then history" on 2 December. "Who changed this, and
when?" is asked from the record, not from the log.

**Before → after.** Open the Audit log, search for the record's id → one tap from the record.

**Checked.** A screens test: the link on a record's page, none on a list, on a missing record or
without the log; `pnpm verify`. Phone test P1282. Someone without `audit.read` sees their own rows
of the record, as the log already answers them. No new route, write or table.
