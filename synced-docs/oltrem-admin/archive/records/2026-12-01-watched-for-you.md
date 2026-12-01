---
title: "Watched for you: what the portal caught, on Reports and in the Monday email"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [this commit; archive/proposals/2026-11-28-positioning.md]
---

# Watched for you

**Changed.** Reports' Services tab gains "Watched for you": problems the portal found, how many were
fixed and how many are still open, against the period before. The Monday summary email opens with
the same lines. **Why.** The positioning's second pick: the owner's report that proves the portal
is worth paying for. The Monday summary already carried the business numbers; it now says what the
portal caught and fixed.

**Before → after.**

| | Before | After |
|---|---|---|
| Reports, Services | Connections only | Watched for you too |
| Monday summary | work, money, steps, website | what was watched first, then the same |

Parts: `ReportProvider.summary` (core-module), the alerts module's `report`, `summaryGroups`'
first group (analytics).

**Checked.** `pnpm verify` (summary in the commit); phone tests P1133-P1134. Not checked on a live
portal yet.
