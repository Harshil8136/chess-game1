---
title: "@oltrem/campaigns: errors, not built yet, tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/campaigns/src/errors.ts, modules/campaigns/test]
---

# @oltrem/campaigns: errors, not built yet, tests

> Part of [the @oltrem/campaigns README](../README.md).

## Errors

| Code | When |
| --- | --- |
| `KIT-E-2501` | not possible at this stage |
| `KIT-E-2502` | not ready to send (the detail names what is missing) |
| `KIT-E-2503` | the list could not be read |
| `KIT-E-2504` | the list is longer than the settings allow |
| `KIT-E-2505` | an unsubscribed or complaining address stays on the list |

## Not built yet

- The unsubscribe page is English only.
- Opens and clicks are first times, not counts.
- The mailbox provider is read from the domain alone (a Google-hosted company domain counts as
  other).
- A sent campaign's files are never removed after a time.
- The watch reads at a run's start, so it pauses at most one run after the limit.

## Tests

In the Workers runtime beside IAM, on real tables, the email module stood in for by a scripted bulk
pipe. `campaigns.test.ts` covers the engine; the other files name what they hold in their first
lines. The client template's screens test runs a campaign end to end on the pages.
