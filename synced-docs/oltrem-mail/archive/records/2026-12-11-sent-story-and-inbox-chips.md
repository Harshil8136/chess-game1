---
title: "Sent tells each email's story; Inbox filter chips (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [modules/email/src/write-page.tsx; modules/email/src/written.ts; modules/mail/src/inbox.ts; modules/mail/src/inbox-pages.tsx]
---

# Sent tells each email's story; Inbox filter chips

**Changed.** Batches 3 and 4 of the owner's email overhaul. An email opened in Sent shows its
steps with their times: Written, Handed to the service by name, then Delivered, Bounced for good,
Bounced for now, Refused, Delayed or Reported as spam, and Opened or Clicked when tracked; the
service's reason, and a **What to do** line checked against the code (a bounce for good or a
spam report puts the address on the do-not-mail list; a bounce for now is not retried, and a few
in a month list it). A problem shows **Send again** beside the steps. Sent's rows and the open
email read their state from one helper, so a state looks the same everywhere. The Inbox has a
row of chips under the search box (All, Unread, Starred, Has attachment, one per label), plain
links that combine with a label; `GET /api/mail/inbox` takes `filter`.

**Why.** One word per email hid why it failed; the Inbox had no quick way to narrow the list.

**Before → after.** Sent: one word → the steps, the reason and what to do. Inbox: search only →
chips, with no extra read. Selecting several conversations already existed and was left as is.

**Checked.** `pnpm verify` (summary in the commit); `delivery-story.test.ts`, `inbox.test.ts` and
`inbox-pages.test.ts`. Not checked: on a phone. The hand-over to the service has no stored time,
so that step shows none.

**Batch 5, same push.** A sent campaign's People part has chips (Delivered, Bounced, Reported as
spam, Left the list, Not sent; Opened and Clicked only when it tracks), 100 a page
(`GET /campaigns/:id/recipients` `status`, `page`). Add contacts has **Check first**
(`POST /lists/:id/import?preview=1`): new, already on the list, on the do-not-mail list and
invalid, with the first 5 rows, then **Add them**; nothing is written until then. Templates
already had Phone, Desktop and Dark previews and a Test button.
