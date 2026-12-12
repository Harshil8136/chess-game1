---
title: "Where a person's mail goes: their own email, the portal, or both"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [modules/mail/src/inbox.ts, modules/mail/src/people.ts, modules/mail/migrations/1028_mail_delivery.sql]
---

# Where a person's mail goes: their own email, the portal, or both

**Changed.** Each person's mailbox has `delivery`: `personal` (forwarded to their sign-in address and
not kept), `portal` (kept, as before) or `both`. New setting `mail.people_delivery` (default
`personal`) decides it for people added later only. The owner of a mailbox, or whoever manages it,
changes it on Mailboxes (`PATCH` field `delivery`, audited `mail.mailbox-delivery`). Migration 1028
adds `delivery` and `personal` (their address, kept current by `mail.people`).
**Why.** The owner wanted staff mail to reach their own email by default, with the portal's inbox
and both as choices.
**How it stays safe.** Cloudflare forwards only to a verified address, so Cloudflare is asked to
email the person its link, at most once a day. Until it is pressed, or if a forward fails, the
portal keeps the mail and the mailbox says "Waiting for ... to press Cloudflare's link"; a warning
names the person and is resolved once verified. An address on the mailbox's own domain, or the
mailbox itself, counts as `portal` (no loop). Tests' probes and leavers (`goes_to`) are never
forwarded.
**Before -> after.** Every person's mail kept in the portal -> kept, forwarded or both, by mailbox.
**Checked.** `modules/mail/test/people.test.ts` (default, unverified, forward throws, both, portal,
loop, who may change it, setting change, alert) and `inbox-pages.test.ts`. Not checked: a live
Cloudflare zone, or that the kit's route check lets an owner with only `mail.inbox.read` reach the
route (it now asks for the right to read, then the handler decides). Re-asking runs in the hourly
`mail.people` run, not only the daily repair.
