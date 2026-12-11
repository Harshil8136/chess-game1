---
title: "Mail refresh: inbox placement and Inbox health (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [vendor/mail from oltrem-mail 10c3469; templates/client/migrations/1026_campaigns_tracking.sql]
---

# Mail refresh: inbox placement and Inbox health

**Changed.** The kit takes Oltrem Mail 10c3469 (the owner's email overhaul of 11 Dec, batches 1,
2 and the email AI tools): campaigns untracked unless their own switch is on (migration `1026`,
in the client template), a Feedback-ID on bulk mail, more promotion and phishing signs, a 0.1%
complaint pause, a postal address in the campaign footer, the page Email, **Inbox health**, and AI
actions `check_inbox_placement`, `find_campaigns`, `find_mail`, `read_conversation`, `tidy_mail`
and `mail_subscriptions`. Mail's own records say how each works.

**Why.** His ask that every email lands in the main inbox; no sender can force Gmail's Primary
tab, so the portal removes every sign it adds and shows what is left.

**Before → after.** Mail 617cd77 → 10c3469; template migrations 24 → 25 files.

**Checked.** `pnpm verify` (summary in the commit); phone tests P1840-P1844. Not checked: a real
send to Gmail from a portal.
