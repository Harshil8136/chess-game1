---
title: "People's mailboxes: a real mailbox for each person, made from the people list"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [modules/mail/src/people.ts, modules/mail/migrations/1027_mail_people.sql, modules/mail/src/inbox.ts]
---

# People's mailboxes: a real mailbox for each person, made from the people list

**Changed.** The job `mail.people` makes each active person a mailbox on the route domain (first
name, then first.last, then a number), with its rule and a test message the inbox recognises and
does not keep. Leavers' mail goes to a chosen mailbox, unknown addresses may be kept in one, a
mailbox may copy to a verified address, owners read and answer their own, and a daily repair remakes
missing rules and the catch-all. Three settings, all off or empty by default; migration 1027.
**Why.** The owner wanted staff to have real mailboxes without adding each by hand.
**Before → after.** Mailboxes added one at a time, unknown mail refused → made from the people list.
**Checked.** `modules/mail/test/people.test.ts` (address, reconcile, probe, leavers, unknown, copy,
owner access, repair, alerts, off). Not checked: a live Cloudflare zone; the kit's wiring of `people`
and `alerts`; that the kit's route check lets a person with no inbox right reach their own mailbox.
