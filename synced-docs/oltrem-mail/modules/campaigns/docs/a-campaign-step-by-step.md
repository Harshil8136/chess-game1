---
title: "@oltrem/campaigns: a campaign, step by step"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/campaigns/src/campaigns.ts, list.ts, message.ts, pages.tsx]
---

# @oltrem/campaigns: a campaign, step by step

> Part of [the @oltrem/campaigns README](../README.md).

## Writing it

| Stage | What happens |
| --- | --- |
| Draft | A name and a place, then a subject, plain-text message with merge fields, and people. Only a draft is changed or deleted |
| A saved list | **Send email** on a list opens `/campaigns?list=<id>`: a draft named for the list and the day |
| **Add people** | **Saved list** (`POST /campaigns/:id/use-list`), which records why each person may be emailed; no CSV or typed address. A draft nobody is on takes the first list whole; later ones add, or replace on the builder unless **Keep the people already on it** is ticked. **Take people off** too |
| From | A bulk sender the person may use, on a passing domain, the domain's bulk default first; changeable until sent or cancelled. An address that also sends everyday mail is warned against |
| Merge fields | `{{first_name}}`, or `{{first_name\|there}}` with words for empty; `{{email}}` and `{{name}}` always exist |
| **Personalization** | Each field the message names, with its state (From a column, N empty, **N would be blank**, Same text for everyone), **Value from** (a column, a known other name such as `Celular` for `phone`, or `SAME_FOR_EVERYONE` `-`) and **Default value**, saved by `POST /campaigns/:id/fields`. A field anyone would get blank stops the start until it has a default |
| The message | The text with the locked footer (business name, address, contact, then `campaigns.footer` if set), the unsubscribe link and headers, plus an HTML copy as a plain letter. The preview is the first person's, with the likely Gmail tab (`tabSigns`); it promises nothing |
| Template | Instead of text, a saved template for campaigns the person may read (a Write-only one is refused); its version is fixed at the start |
| Files | Kept by the email module: everyone's, or each person's (an address in the file name, or the list's `file`, `files`, `attachment`, `attachments` or `archivo` column, split by `;`). Over 10 MB, up to 95 MB, goes as a 30-day link. With per-person files, someone without one is skipped and counted first. Sent one email a call through Brevo or Resend; another provider waits and says so. Only a draft takes or loses files |
| A test | To the signed-in person, as the first person gets it, subject `[Test]` |
| Approval | Over `campaigns.approval_over` (1,000; 0 for none) it is asked for, with an alert; another approver says yes (it starts) or no with a note; a change to words, fields or files withdraws the ask. When nobody else may approve (up to `PEOPLE_CHECKED` 50 checked; not the Vendor), an Owner or the Vendor with `campaigns.approve` approves alone, audited `approvedAlone` |
| Pace | Messages a run (1 to 1,000), a daily cap, sending hours and days in the client's `timeZone`; empty uses the settings; **Track opens and clicks**, off by default (2026-12-11); changeable while running |
| Start | Now, or in 1, 3, 12, 24 or 48 hours (90 days by API). It needs the gate (`gate.ts`): subject, message, people, filled fields, none of a new design's starting words or its sample link, business details, one person with consent, a passing sender; what is missing is named. **Back to draft** undoes a later start before anyone is sent to |

## Sending it

| Stage | What happens |
| --- | --- |
| A run | `campaigns.send` every five minutes while a campaign sends or waits to start, else one query and an hourly sleep; a start or resume wakes it. Each due campaign, oldest first, gets its next people up to its pace, `campaigns.chunk_size`, the plan's share, the company's `campaigns.daily_limit` (UTC) and its own cap. The claim (who goes under which key) is written first, then the bulk pipe is called (batches of 100 where taken), route found once; each slice first checks do-not-mail, consent and list-left in one query and leases a journal row. Old claims stay until the one batch recording everyone, counters and the run's line (`campaigns.run`) |
| Outcomes | Sent; refused; skipped (do-not-mail, no-reply, no mail server); not sent (next run) |
| While it runs | People added or waiting ones taken off. The wording or template changes only while paused, as a new version |
| Waits | Outside its hours; a sender that cannot carry bulk (warning); the day or the provider's allowance used up (until 00:05 UTC); a named slow down. Refusals three runs in a row (`REFUSALS_TO_PAUSE`) pause it, critical alert |
| Unclear | No answer is resent under the same key next run while the provider honours keys (Resend, 24 hours). Unkeyed, or after 23 hours (`REPEAT_WITHIN_MS`), those people are unclear until someone with `campaigns.send` sends again, counts them sent or not. A run that died is settled from the email module's rows first |
| Who got what | The People tab reads what became of each message from the email module's report (one join, 100 a page): Delivered, Bounced, Reported as spam, Left the list, Not sent, Opened and Clicked only when tracked |
| Pause, resume, cancel | A pause stops runs until resumed; a cancel ends it, the unsent staying unsent |
| **Run now** | `campaigns.run`: the next run at once, within every limit (`POST /campaigns/:id/run`, audited `campaigns.run-now`); a later start starts now. A run holds the campaign four minutes (`held_until`), so pressed mid-run it sends nothing and says so |
| Run log | The newest 20 runs, waits and failures (`run_log`) with who pressed Run now; the page shows eight, refreshed every 10 s. Each run keeps the provider's answers for the unsent (`answers`), the top five shown |
| A run that fails | Caught for that campaign alone: its page and the audit (`campaigns.run-failed`) say why, with a warning; three in a row pause it, critical |
| The sender's name | Every half hour after 200 sent, the latest 1,000 reports are read: over 0.1% spam or 5% hard bounces pauses it, critical alert (`campaigns.protect`) |
| Sent | Once nobody waits: marked sent, figures audited, and the starter emailed once with `campaigns.summary` |
| Tidying | **Delete blank drafts** (`POST /campaigns/remove-blank`; the job also does it for those untouched 7 days); finished ones are archived singly or with **Archive finished**, back with **Take out of the archive**; nothing archived is deleted |

Each message carries the key `campaigns:<campaign>:<person>`, where delivery reports find it. With
no provider ready for the sender's domain, the campaign waits and says why.
