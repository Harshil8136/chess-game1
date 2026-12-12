---
title: "Replies must arrive: every sender address is checked, shown, alerted and fixed"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [modules/email/src/replies.ts, senders.ts, modules/mail/src/replies.ts]
---

# Replies must arrive: every sender address is checked, shown, alerted and fixed

**Changed.** Each sender address gets a Replies line in its domain's check: a real MX and, for
Cloudflare Email Routing the add-on can read, a rule that receives that exact address. Shown in
Ready to send, Inbox health, Write and the health check; checked when an address is added; the
add-on adds the one missing rule, audited (`email.replies-fix`), or raises a critical alert once a day.
**Why.** On 12 December a portal sent as an address with no routing rule and every reply bounced (550 5.1.1).
**Before → after.** Nothing looked at replies → a warning that never stops mail, a self-made rule or an alert.
**Checked.** Tests in the email and mail packages (the line, the fix, the alert once a day, the read
budget, the add path). Not checked: Cloudflare's rules-list and catch-all answers against a live
zone; the client wiring of `alerts` (the kit's side).
