---
title: "Audit log signals read through their own indexes; 7 days by default"
status: record
owner: vendor
last_verified: 2026-12-16
sources: [this commit]
---

# Audit log signals read through their own indexes; 7 days by default

**Changed.** Migration 0183 adds six partial indexes on `oltrem_audit_log (seq)`, one per signal
filter (key calls, AI calls, downloads, flagged sign-ins, probes, sensitive changes), each WHERE
the filter's own text in core-audit `src/audit.ts` (now exported; a test holds index and text
together and checks the plan). Each filter starts with `json_valid(details)`, so a row whose
details are not JSON matches none instead of failing its write. The Audit log opens on the last 7
days instead of 30.
**Why.** D1 plan batch 2 (the owner's pick of 2026-12-15, "batches 1 to 4"), after the redesign's
phase 6 cut audit reads and writes.
**Before → after** (local, D1 rows_read over 30,000 rows in 30 days): a page filtered by a signal
2,500 to 20,000 → 51 rows; the day counts of the default range 60,000 → 14,066. A row with no
signal costs no extra write; one with a signal one more per signal.
**Not done.** Removing the at, id UNIQUE and target indexes, and seq AUTOINCREMENT: the redesign
thread asks the owner. Refused-outcome filter: bound as a parameter, so a partial index would not
be used.
**Checked.** core-audit signal-indexes test, screens audit-log tests; `pnpm verify`.
