---
title: "Bounce kinds, cleaner imports, picture notes, reply reminders, invites (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [modules/email/src/bounce.ts; modules/email/src/lists.ts; modules/email/src/html-text.ts; modules/email/src/invite.ts; modules/mail/src/inbox.ts]
---

# Bounce kinds, cleaner imports, picture notes, reply reminders, invites

**Changed.** Batch 7 of the owner's email overhaul, from the feature-gap research.

- **Bounce kinds.** `bounceKind()` reads the stored outcome, `permanent` flag and reason and says
  hard, soft or blocked (5.7.x blocked; 4.x.x and 5.2.x soft; 5.1.x hard; then the provider's
  words). Sent's delivery story says the kind in plain words. Nothing is stored and behaviour is
  unchanged: `permanent` alone still puts an address on the do-not-mail list.
- **Import Check first.** The preview also counts people whose domain is already known to take no
  mail (`noServer`, read from the stored mail-server table, no DNS call) and names shared inboxes
  such as info@ as a warning.
- **Picture descriptions.** Pictures without a description (`alt`) are a new sign in
  `promotionSigns` (`noAlt`), on Check it and `GET /inbox-check`; 1-pixel images are ignored.
  Pasted-HTML designs are checked too.
- **Remind me if no reply.** A reply from the inbox takes 1, 3 or 7 days. It reuses the snooze:
  an answer clears it; otherwise the conversation comes back unread and marked "No answer yet".
- **Add an invite.** Write has **Add an invite** (title, day, start, end, place): an RFC 5545
  `invite.ics` attached through the existing files route, in the company's time zone.

**Why.** A bounce reason alone did not say whether to fix the address or wait; lists imported
dead domains; image-only mail reads as promotion; follow-ups were remembered by hand.

**Not built.** Double opt-in: lists have no public sign-up form yet, so it needs a public route
and a token table (the owner's yes). Replied marks in Sent: needs a read across the email and
mail modules; its own batch. Saved replies already existed.

**Checked.** `pnpm verify` (summary in the commit); `bounce.test.ts`, `before-send.test.ts`,
`lists.test.ts`, `templates.test.ts`, `invite.test.ts`, `write-composer.test.ts`,
`inbox.test.ts`, `inbox-pages.test.ts`. Not checked: on a phone.
