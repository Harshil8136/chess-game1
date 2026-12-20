---
title: "Compliance core: consent records, marketing-only unsubscribe, locked footer, the gate"
status: record
owner: vendor
last_verified: 2026-12-20
sources: [modules/email/src/consent.ts, modules/email/migrations/1029_email_consent.sql, modules/campaigns/src/gate.ts]
---

# Compliance core: consent records, marketing-only unsubscribe, locked footer, the gate

**Changed.** Migration 1029 adds `email_consent` and `email_consent_log`, filled from the saved
lists' members (asked is express, customers a purchase ending 730 days after it was added, other
none; `method = import`). `consent.ts` has `endsAt`, `mayMarket`, record, extend, withdraw and a
keyed hash. An unsubscribe or a spam report lists `bulk` only and withdraws consent; only a hard
bounce lists `all`; a 5.7.x refusal lists nobody and raises an alert. Campaign mail carries a
`mailto:` beside the link, a footer built from `quotes.business_details`, and runs `gate.ts` on
start. Each run skips anyone without consent that day. The CSV, typed and picked routes and the
sample file are gone; a saved list is the one way in.
**Why.** CASL and CAN-SPAM proof of consent, and invoices that no longer stop at an unsubscribe.
**Before -> after.** Consent only on the list; complaints barred all mail; a footer with a digit ->
a consent record with an end date, marketing-only stops, a locked footer and a gate.
**Checked.** `email/test/consent.test.ts`, `email.test.ts`, `campaigns/test/gate.test.ts`,
`campaigns.test.ts`. Not checked: a live unsubscribe by mail (the `mailto:` is the sender's own
address, and nothing reads that mail yet), the signup form and the preference page (later phases).
