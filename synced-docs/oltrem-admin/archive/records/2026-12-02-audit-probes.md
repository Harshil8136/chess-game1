---
title: "Audit log: probes as a signal, a run of them as one row"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-audit/src/audit.ts, packages/screens/src/audit-log.tsx]
---

# Audit log: probes as a signal, a run of them as one row

**Changed.** Phase 4 of the Audit log. The signals over the log gain Probes: calls to public
addresses that do not exist, counted over the range, a tap to their rows (`signal=probes`). A run
of them from one address with no pause of 15 minutes is one row, "tried 6 public addresses that
do not exist", opening to each address as it was asked for. Probes from different addresses stay
apart; before, they merged into one row whatever the address.

**Why.** The owner asked for the next phases on 2 December; someone trying addresses is the first
thing an investigation looks for, and one row a run keeps the log readable.

**Before → after.** Six probes → six rows (or one "6 times" row hiding the addresses) → one row
listing each, and a Probes count beside Refused.

**Checked.** Tests for the count and the filter, the folding by address and the chip; `pnpm
verify`. Phone test P1263 reworded. No new write and no new table: the count is one more SUM in
the query that already counts the signals.
