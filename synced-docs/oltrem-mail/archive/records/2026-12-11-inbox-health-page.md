---
title: "Inbox health: one page for landing in the inbox (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [modules/email/src/health-page.tsx; modules/email/src/email.ts GET /health]
---

# Inbox health: one page for landing in the inbox

**Changed.** Batch 2 of the owner's email overhaul: Email, **Inbox health** (`/email/health`,
beside Usage and limits) answers "will our email land in the inbox?" in one place. A band at the
top says Ready for the main inbox, Needs attention or Not ready. Under it: each sending domain's
stored checks (DKIM and SPF through the provider, DMARC) with the fix and a link to Addresses;
the last 7 days' bounces and spam reports against Gmail's lines (complaints under 0.1%, blocked
at 0.3%; bounces under 2%, cleaning at 5%), judged only past 100 sent; whether every service
tracks; the honest word that no sender can force Gmail's Primary tab, with a link to the
Notifications page's filter, contact card and test; and the free watch tools (Gmail Postmaster
Tools, Yahoo Sender Hub, Microsoft SNDS).

**Why.** The answer was spread over Ready to send, the campaign page and the address hints.

**Before → after.** Three places, none with rates → one page, two D1 reads, no provider or DNS call.

**Checked.** `pnpm verify` (summary in the commit); `health-page.test.ts` covers no mail yet,
complaints over 0.1% and at 0.3%, a failing domain check and every service tracking. Not checked:
on a phone (the owner's test).
