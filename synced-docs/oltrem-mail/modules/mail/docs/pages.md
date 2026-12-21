---
title: "@oltrem/mail: pages, tables"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/mail/src/inbox-pages.tsx, forwarding-pages.tsx, pages.tsx, try-here.tsx, modules/mail/migrations]
---

# @oltrem/mail: pages, tables

> Part of [the @oltrem/mail README](../README.md).

## Pages

| Page | What it holds |
| --- | --- |
| Inbox (`/email`, Email's own address; `/email/inbox` answers 301) | Drawn as Gmail draws mail (`MailShell`, `ConversationRow`): folders in Gmail's groups (Inbox, Assigned to me, Starred, Snoozed, Sent, Drafts; Updates, Archived, Spam, All under More), labels with a +, the Mail storage gauge (`addMailPane`); on a phone, chips and a round Compose. Rows show the star, who, when, subject, label chips, a paperclip, the assignee, "Reply due in N h", and on a computer hover actions. A top bar with search, tick-all and the commands, each with Undo (but sweep and block). Swipe left archives, right marks read. Quick settings (Split or Full, Default or Compact, Conversations or Board, in cookies); Gmail's shortcuts (`src/reader/keys.js`, `?`). Changes show before the answer (`data-optimistic`), restored if refused. Unread count beside Inbox on every Email page (`addMailFolderCounts`) |
| A conversation (`/email/t/:id`) | Beside its list, read when opened, with the same commands, its snooze, mute or wait, Unsubscribe for list mail, older messages folded; Assign, Done or Reopen, Waiting on them, internal notes with @mentions; **Reply**, **Reply all** and **Forward** buttons; the reply box sends from the mailbox with Undo, folds the quoted history, takes 3 files and Send later, and offers **Quick replies** (the person's letters, name filled in; `/` filters). A forward does not start the "No answer yet" clock and leaves an inbound message's files behind |
| Labels (`/email/settings/labels`; `/email/labels` answers 301) | Make, rename, recolour, remove |
| Mailboxes and rules (`/email/settings/mailboxes`; `/email/mailboxes` answers 301) | Each mailbox with its state and what blocks it (a person's shows who it belongs to, Tested or Not tested yet, and where its mail goes); add, change (name, copy address), switch off, delete; automatic reply; People's mailboxes (the three settings); rules; blocked senders; the room used |
| Forwarding (`/email/settings/forwarding`; `/email/forwarding` answers 301) | Two views. **ImprovMX**: Connect (one field), then the account with Disconnect and Add a domain, and per domain its aliases (Change, Delete), Add the alias, Check its records and Recent mail (`?view=improvmx&mail=<domain>`). **Cloudflare** (resting while ImprovMX is connected, with its jobs): domains with where mail goes, Move from ImprovMX, Move back, Check again; aliases with each person's link state; add; Import from ImprovMX (key never kept) or a paste. Opens on ImprovMX unless only Cloudflare forwards |
| Mail setup (`/email/settings/mail`; `/email/mail` answers 301) | The route's line, the steps, the Email Routing form, domains with missing records and **Write them**, staff addresses, the test, Stop; a step not ready says whether Mail is ticked at setup or turned on in Features |

On the builder's computer, Forwarding and Mailboxes show **Send a test** (`src/try-here.tsx`).
Someone who may only read sees everything, nothing to change.

## The tables

Never KV (M-3).

| Migration | What it makes or adds |
| --- | --- |
| `1001` | `mail_cloudflare` (a row a company: domain, zone, Routing and sending states, mode, address, blockers, test and check times) and `mail_cloudflare_addresses` (staff addresses, verified time) |
| `1002` | `mail_mailboxes`, `mail_threads`, `mail_messages` (headers, snippet, attachment names, checks, score; never the body), `mail_search` (FTS5, contentless), `mail_blocked`, `mail_rules` |
| `1004` | Threads' `updates`, `muted`, `snoozed_until`; `mail_senders` (a person's move, unsubscribe ways, when left) |
| `1005` | Mailboxes' automatic reply (`auto_*`); senders' `auto_replied_at`; threads' `waiting_since`, `nudged` |
| `1007` | `mail_forward_domains` (zone, where mail goes, the old service, records kept for Move back, SPF added), `mail_aliases` (people as JSON, rule, in step, counts); addresses' `asked_at` |
| `1008` | `mail_cloudflare.test_to`, `test_asked_at` |
| `1016` | Threads' `starred`; `mail_labels`; mailboxes' `stored_bytes` |
| `1019` | `mail_threads_unread` (Home's card) and `mail_messages_received` (retention) |
| `1022` | Drops the unread `mail_messages_age` index |
| `1027` | Mailboxes' `owner`, `goes_to`, `copy_to`, `probe`, `probed_at`, `alerted`; `mail_cloudflare.repaired_at` |
| `1028` | Mailboxes' `delivery` (where a person's mail goes) and `personal` (their own address) |
| `1030` | Speed: threads' `box` (generated), `snippet`, `who`, `files` and the index on mailbox, box and time (replacing the list index); mailboxes' `messages`; senders' `threads`; the unread index with the mailbox; the sender index on messages dropped |
| `1032` | The Updates tab's unread count: a partial index of unread Updates conversations |
| `1034` | Team: threads' `assignee` and `status` (partial indexes `mail_threads_assignee`, `mail_threads_done`), `mail_notes` (4000 characters at most), mailboxes' `reply_target_hours`, rules' `assign` action |
