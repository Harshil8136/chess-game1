---
title: "Audit log: an alert when one address is refused again and again"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-audit/src/module.ts, packages/core-config/src/parts.ts, packages/core-config/migrations/0108_parts_audit_watch_off.sql]
---

# Audit log: an alert when one address is refused again and again

**Changed.** Phase 5 of the Audit log. A new check, `audit.refused`, reads the refused rows of the
last 15 minutes by address every five minutes. One address refused 20 times or more fails it; the
second failure in a row opens an alert through the existing Status and Alerts machinery, emailed
to the alert recipients, naming the address, the count and how many were addresses that do not
exist. It is an extra, Watch for refused calls, under Settings, Modules, Audit log, and starts off
as cron features do (the owner's rule); migration 0108 adds it, off, to a list already saved.

```mermaid
flowchart LR
  T[Tick, every 5 min] --> C{audit.watch on?}
  C -- no --> N[nothing read]
  C -- yes --> Q[Refused rows, last 15 min, by address]
  Q -- one address 20+ twice in a row --> A[Alert: address, count, probes]
  Q -- fewer --> OK[ok, an open alert resolves]
```

**Why.** The owner asked for the next phases; repeated refusals from one address (keys guessed,
addresses tried) are what an alert should catch.

**Cost.** No new table and no new write; on, one indexed read every five minutes.

**Checked.** Tests for the check (an older run and 19 refusals pass, 20 fail with the words), the
extra's place in the switches and migration 0108 (once, history, version); `pnpm verify`. Phone
test P1267. Not checked: a real alert email.
