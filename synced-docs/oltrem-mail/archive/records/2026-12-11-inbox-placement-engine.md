---
title: "Inbox placement: campaigns untracked, Feedback-ID, more signs (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [modules/email/src/bulk.ts; modules/email/src/before-send.ts; modules/campaigns/src/campaigns.ts; modules/campaigns/src/message.ts; modules/campaigns/migrations/1026_campaigns_tracking.sql]
---

# Inbox placement: campaigns untracked, Feedback-ID, more signs

**Changed.** Batch 1 of the owner's email overhaul (2026-12-11, "all emails in the main inbox").
Campaigns ask the provider not to track opens and clicks unless their own **Track opens and
clicks** switch (Pace) is on (the owner's pick: off by default, a switch per campaign; migration
`1026`). Every bulk message carries `Feedback-ID: <campaign>:bulk:oltrem` for Gmail Postmaster
Tools. Write and the campaign preview name more signs: link shorteners, mostly pictures, links
whose words show another site (said on their own, as phishing), and on campaigns a fake `Re:` or
`Fwd:` subject and a subject over 90 characters. A campaign pauses itself above 0.1% spam
reports (Gmail's target) instead of 0.3% (where Gmail blocks). A campaign does not start until
its footer holds a postal address (a number).

**AI tools** (the owner's ask that any AI can run email through the connector): email's
`GET /inbox-check` and the action `check_inbox_placement` (the same signs, with Write's advice);
campaigns' `find_campaigns`; Mail's `find_mail`, `read_conversation`, `tidy_mail` and
`mail_subscriptions`. A module keeps 8 actions at most (the kit's cap), so `create_template` became
a task step; replies still go through `send_email`, which waits for a yes.

**Why.** No sender can force Gmail's Primary tab (support.google.com/mail/answer/3094499); what
it can do is stay under every provider's rules and add no marketing signs. The research is the
project's `oltrem-email/2026-12-11-inbox-placement-research.md`.

**Before → after.**

| | Before | After |
|---|---|---|
| Campaign tracking | the provider's setting | off unless the campaign's switch is on |
| Complaint pause | above 0.3% | above 0.1% |
| Postmaster data per campaign | none | `Feedback-ID` |
| Footer | not empty | not empty, with a number |

**Checked.** `pnpm verify` (summary in the commit); new tests in `before-send.test.ts`,
`bulk.test.ts` and `campaigns.test.ts`. Not checked: a real send to Gmail (the container reaches
no portal); Resend still tracks when its domain's switch is on, which the portal cannot read with
a send-only key.
