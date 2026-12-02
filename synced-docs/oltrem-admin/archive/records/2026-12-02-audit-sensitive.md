---
title: "Audit log: sensitive changes as a signal and an alert"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-audit/src/audit.ts, packages/core-audit/src/module.ts]
---

# Audit log: sensitive changes as a signal and an alert

**Changed.** Phase 8 of the Audit log. A Sensitive signal beside Probes counts the changes that
went through to who may do what (roles, grants, keys, invitations; not signing in or out), to
people, settings or privacy requests, a restore, and every removal (`SENSITIVE`), with a tap to
them (`signal=sensitive`). The extra Watch for refused calls became Watch the Audit log: besides
`audit.refused`, its `audit.sensitive` check fails while a person's sensitive change is under 15
minutes old, so one change opens an alert naming who and the last action. The Vendor's own work
and the portal's jobs do not raise it. Still off at first; no migration, since the extra's id is
unchanged.

**Why.** The owner picked "Timeline, sensitive, look" on 2 December: these are the changes an
owner wants to hear about without reading the log.

**Checked.** core-audit tests (the signal counted and narrowed to; the check passing on reads,
sign-ins, refusals, the Vendor, jobs and ordinary changes, failing on a grant and a removal), the
chip test; `pnpm verify`. Phone test P1291, P1267 reworded. No new write or table: one more SUM in
the count, and one read every five minutes on the time index while the extra is on.
