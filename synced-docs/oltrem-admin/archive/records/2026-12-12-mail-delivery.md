---
title: "Mail refresh: where a person's mail goes (2026-12-12)"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [vendor/mail from oltrem-mail f91e5a2]
---

# Mail refresh: where a person's mail goes

**Changed.** The kit takes Oltrem Mail f91e5a2. Each person's mailbox has a choice: their own
email address (the default, `mail.people_delivery`), the portal's inbox, or both. Mail to their
own address goes only once Cloudflare has verified it (Cloudflare emails them a link); until then
it is kept in the portal and the mailbox says so, with a warning alert. Whoever manages mailboxes,
and the person themself, may change it on Mailboxes. Template migration 1028.

**Why.** The owner's ask (12 Dec): an authorized person chooses where each person's mail goes, the
default being their personal email.

**Checked.** `pnpm verify` (summary in the commit); phone test P1920. Not checked: on a phone.
