---
title: "CRM pages rebuilt: colour, HubSpot-level details, add from a record"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/crm, migration 0119_crm_details]
---

# CRM pages rebuilt: colour, HubSpot-level details, add from a record

**Changed.** Companies, contacts and deals gained standard details (status, source, address,
LinkedIn, size, revenue, type, next step) and two dates kept by the system (last contacted, next
activity). The lists and the record page were rebuilt with colour, and a related panel's "+ Add"
opens a page that links the new record back. A won deal makes its company and contacts clients.
**Why.** The owner called the pages broken, stale and far from a modern CRM, with too few fields.

**Before → after.**

| | Before | After |
|---|---|---|
| Add a contact | 7 fields | 7 plus Sales, Contact and Address groups |
| Lists | plain text, buttons unstyled | status pills, logos, avatars, follow-up dates |
| Record page | three narrow columns; on a phone all parts at once | timeline beside related; one part a tab on a phone |

The phone tabs never hid the other parts: `max-@5xl:hidden` is not Tailwind 4 syntax
(`@max-5xl:hidden` is).

**Checked.** `pnpm verify`; the pages at 1440 and 390 px, light and dark, on a local portal;
phone tests P1460-P1464.
