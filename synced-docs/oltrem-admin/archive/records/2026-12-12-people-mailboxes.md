---
title: "Mail refresh: a private mailbox for each person (2026-12-12)"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [vendor/mail from oltrem-mail 54f49bb; templates/client/src/index.ts]
---

# Mail refresh: a private mailbox for each person

**Changed.** The kit takes Oltrem Mail 54f49bb. With Mail's setting "A mailbox for each person"
on (off by default), every active person gets `firstname@` the route domain (or
`firstname.lastname@`), its Email Routing rule, and a test message that proves it arrives. A
person's mailbox is private to them. A person who leaves keeps their mailbox; new mail goes to the
leavers' mailbox. Mail to an unknown address can be kept in one mailbox (a catch-all to the
Worker), and a mailbox can copy each message to a verified address. A daily repair makes missing
rules again; failures raise alerts and fixes are audited. The template hands Mail `people` (from
`iam_principals` and `users_profiles`) and `alerts`, and hands `alerts` to email for the Replies
check (oltrem-mail 968570e). Template migration 1027.

**Why.** The owner's ask (12 Dec): real mailboxes per person on Cloudflare, set up from the people
list, never a bounce, with fallbacks, logging and repair.

**Checked.** `pnpm verify` (summary in the commit); phone tests P1917-P1919. Not checked: on a
phone, or against a live zone (the next step turns it on for the Vendor's portal).
