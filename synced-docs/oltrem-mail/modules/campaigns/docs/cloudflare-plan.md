---
title: "@oltrem/campaigns: the Cloudflare plan, leaving the list, the pages"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/campaigns/src/campaigns.ts, pages.tsx, module.ts]
---

# @oltrem/campaigns: the Cloudflare plan, leaving the list, the pages

> Part of [the @oltrem/campaigns README](../README.md).

## The Cloudflare plan

The run follows Status's `health.cloudflare_plan`. Free: at most `RUN_MAX.free` (50) messages and
the plan's outside calls less `CALLS_KEPT` (10), stopping before the day's database writes run out
(`WRITES_PER_EMAIL`, ~10 rows each; unmeasured, `UNMEASURED_RUN` 10 a run; a list past them is refused). Workers Paid: up to 1,000 messages, and writes past the allowance are billed, not refused.
**Room today** (`GET /room`) shows what is left. A run never hands a provider more than
its `left`; at none, the campaign waits until the time given, else tomorrow.

**Old campaigns (`filed.ts`, 2026-12-22).** From 70% of the database's size limit, the
`campaigns.file` job moves the people of campaigns that ended 365 days ago, with their messages' rows, to
`archive/campaigns_recipients/<id>/`, 500 a file, each read back before its rows go. The page, filters and
download read the files; the figures are final; unsubscribe links end; reports on those days leave them out.

## Leaving the list

Every message carries `List-Unsubscribe` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`
and a footer link to `/hooks/campaigns/u/<token>`, outside the door: the person's row and an HMAC
under the campaign's own secret. Opening it only asks (scanners open links); each scope is one press (M-4):

| Button | What it does |
| --- | --- |
| **Only “the list's name”** | From a saved list: a mark in `email_list_left`; skipped and not added again from that list. A run looks for people who left only when the newest mark is not older than the last run (one index read) |
| **All campaigns** (main) | Do-not-mail as `unsubscribed`, bulk only; what a mail app's one-click `POST` (RFC 8058) does |
| **Every email** | `unsubscribed` for every message; never narrowed later |

Each offers **Mail me again**, undoing only the person's own choices. Audited as `campaigns.unsubscribe` with its scope, or `campaigns.resubscribe`.
A test's link only says it was a test.

The list is the email module's `email_donotmail`, filled by delivery reports; campaign messages are
marked bulk. On the page an Owner adds addresses (bulk only) and takes off a manual, bounced or
refused one; an unsubscribe or complaint stays (`KIT-E-2505`).

## The pages

| Path | Shows |
| --- | --- |
| `/campaigns` | Stage chips with counts (all, drafts, scheduled, sending, sent, archived) and **Do not mail**; search; **New campaign**; **Duplicate** on each row; **Archive finished** and **Delete blank drafts**, each asking first; **Room today** |
| `/campaigns?show=suppressed` | The do-not-mail list, searched by address, with **Add addresses** and **Take off** |
| `/campaigns/:id` | A draft opens the **builder** (six lines, the message beside them); a campaign that has left opens its **results** (People, Message, Mailboxes tabs). `?tab=settings` or `?view=classic` is the long page: chips (stage, place, starter, sender, version, approver); the commands (test, send or ask, back to draft, pause, resume, cancel, delete, archive, **Run now**); an approval with **Yes, send it** and **No, send it back**; the progress and **Run log**, live every 10 s; unclear people; **From**; **Message**; **Pace**; people; **Files**. **Send me a test** says "on its way" only when `/api/email/ready` is ready |
| `/campaigns/:id` (sent) | **Mailboxes** tab (Gmail, Microsoft, Yahoo and AOL, Apple, others); **Download people**; ten minutes after the last run with no report back, a notice with **Register delivery reports** (`/email/settings/connect#reports`) |
| `/campaigns/:id/live` | The progress alone, one row read, swapped in by `data-live` |

## Search, reports, personal data

- **Search:** `GET /api/campaigns/search?q=` (`campaigns.read`), by name, at visible places.
- **Reports:** `GET /api/campaigns/report?days=&to=` (`campaigns.read`), the Reports page's Email
  tab: people handed out against the period before, a line a day, open and click shares once opens
  are reported, unsubscribes, and each campaign.
- **Personal data** (`personal`): each campaign the address was on, with its name, merge fields,
  state and send time, old campaigns' too (40 files; the rest are named). A campaign's files stay in the bucket behind day-long links and go when the
  draft is deleted.
