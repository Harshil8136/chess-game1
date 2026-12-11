---
title: "Mail refresh: Sent's delivery story, Inbox chips, campaign People (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [vendor/mail from oltrem-mail 20816ae]
---

# Mail refresh: Sent's delivery story, Inbox chips, campaign People

**Changed.** The kit takes Oltrem Mail 20816ae, batches 3 to 7 of the owner's email overhaul: an
email opened in Sent shows its steps (written, handed to the service, delivered, bounced, spam
report), the service's reason and what to do, with Send again on a problem; the Inbox has filter
chips (Unread, Starred, Has attachment, labels); a sent campaign's people are sorted by result;
Add contacts has **Check first**, which counts new, known, do-not-mail and invalid addresses
before anything is written. Batch 7: Sent says whether a bounce is hard, soft or blocked; Check
first also flags domains known to take no mail and shared inboxes; pictures without a
description are a sign; an inbox reply can **Remind me if no reply** in 1, 3 or 7 days; Write can
**Add an invite** (.ics). Mail's records of the same names say how.

**Why.** His ask for much more work on email; each answers a gap the review found.

**Before → after.** Mail 10c3469 → 20816ae; no migration.

**Checked.** `pnpm verify` (summary in the commit); phone tests P1845-P1851. Not checked: on a
phone.
