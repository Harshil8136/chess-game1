---
title: "Audit log: one log table, in a developer console's style"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/audit-log.tsx, packages/core-ui/src/theme.css]
---

# Audit log: one log table, in a developer console's style

**Changed.** The owner found phases 7 to 9 "looks same" and asked for Vercel's style. Taken from
Vercel's design notes (VoltAgent awesome-design-md, as ideas only, no brand): hairline surfaces,
neutral greys with colour kept for problems, and the code face for technical facts. The log is
now one hairline card; each day is a band across it; each row is a line of columns: the time and
the status code in the code face, a dot for the result (green, red refused, amber failed), the
person's initials, the sentence, and where and how at its end. From 1024 px a row is one line
(long words cut with an ellipsis; the row opens for all of it); on a phone the time and code sit
at the right. Done days in the chart are grey, so only refusals and failures stand out. Alerts
keep their own rows.

**Checked.** Looked at on the local portal at 1440 and 390 px, a row opened; a screens test (the
table, the order, a code only when kept); `pnpm verify`. Phone test P1293.
