---
title: "@oltrem/email: Write, the Email pages and the composer"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/email/src/write-page.tsx, pages.tsx, folders.tsx, usage-page.tsx, rich-box.tsx, html-text.ts, written.ts]
---

# @oltrem/email: Write, the Email pages and the composer

> Part of [the @oltrem/email README](../README.md). The parts of Write in detail:
> [Write, continued](write-2.md).

## Write

Email, Compose (`/email/write`) sends one email a person writes. With no
address to send from, the page is the setup: connect an email service (Email, Providers), then read
its addresses (`?intent=discover`, `POST /domains/discover`) or add one. [Ready to
send](bulk-mails-pipe.md#ready-to-send) sits in the Send bar: a green check while every check
passes, words when one needs a look; it opens to every check with Check again (`?intent=recheck`).
A check that stops all mail is one red line atop the card: its fix and Check again (`ReadyStrip`).

**The compose card** (`ComposeSheet`): From, To, Cc and Bcc (folded behind **Cc/Bcc** while
empty), Subject as the heading (**Send separately** once two are in), the message, and a bar: **Send** with its **Schedule send** arrow, a
paper clip (or drop or paste a file, `data-drop-file`), the template picker, Preview,
Ready to send, and **More** (Save draft, Save as template, Words or HTML for `email.write.code`, the
marks). Ctrl or Cmd with Enter sends. On a phone it fills the screen, Send is its plane, the tools scroll, formatting hides
behind **Aa** and the portal's bar hides; on a computer it is one centred column. **Another address** in From opens a dialog for `email.senders.add` or
`email.senders.manage` ([Senders](senders-and-sending-domains.md#senders-and-sending-domains)).
A link may start a new email with `?to=`, `?subject=`, `?body=` (`startFrom`, capped).

**The composer** (`RichBox`, `rich-box.tsx`, shared with signatures): text size and colour, marks,
lists, quote, alignment, link (Ctrl or Cmd K), undo and redo, over a box that shows the email as it will look. The kit's frame script (`data-rich`)
fills the plain box with its HTML, posted with `editor=rich` and cleaned again by `cleanRich`. A
paste keeps only the composer's tags. HTML code pasted or typed (a whole email, a table, a chat's
fenced block: `codeIn`, `isHtmlCode`) becomes the email's HTML for someone allowed code, and words
for anyone else, with a notice. Code is read back as composer lines (`composedCode`).

## The Email pages

Email uses core-ui's `MailShell`, `ConversationRow` and
`ComposeSheet`. The folders sit on the left with Compose on top (on a phone, chips and a round
Compose button).

- **The pane**, the one menu (`shellPane(api, current)`), four places: the inbox's boxes with Sent and
  Drafts and scheduled (`/email?box=…`, Inbox first, then Snoozed, Starred, Sent, Drafts and
  scheduled, Archive, Spam; the rest under More), the labels, a line, then Campaigns,
  Deliverability and Email settings. Without the Mail add-on `/email` shows Sent. Its foot gauges (**Sending today**, `GET /usage/brief`, and an add-on's) link to Usage and limits.  Built from `mailFolders`, `addMailFolders`,
  `addMailFolderCounts` , `addMailPane` and
  `paneExtras`.
- **Pages beside the folders** (`besideFolders`): Deliverability, Campaigns' tabs, and the kit's
  sending log, wired by `createScreens({ frames: { '/email/log': emailFrame } })`.
- **Routes** (`src/places.ts`): `/email` is the inbox, or Sent without Mail; `/email/t/:id` a
  conversation (a sent one with `?box=sent`); `/email/write` Compose. The old routes answer 301
  for one release (`moved`): `/email/inbox`, `/email/sent`, `/email/drafts`, `/email/health`,
  `/email/usage`, `/email/connect`, `/email/senders`, `/email/templates`, `/email/lists`.
- **Drafts and Scheduled**: one page, mail rows, Delete or Take back on the ticked rows.
- **Sent**: cut into days on the company's clock, filtered (all, opened, on the way, problems)
  with counts; an email opens as a conversation with **Forward**, **Send again** and **What became
  of it** as a timeline (Written, Handed to the service, then what it reported), each with its time and reason. A problem adds a "What to do" line (a final bounce or spam report puts the address on the do-not-mail list) and a **Send again** button, which only
  opens a new email in Write. 
- **Usage and limits**, a tab of Deliverability (`/email/deliverability?tab=usage`, `src/usage-page.tsx`), each provider's emails used and left and its reset (`GET /usage`), the add-ons' gauges, and the Cloudflare plan's measured figures (`GET /api/health/budgets`, for readers of System health).

## What is kept

Each email written is a row of `email_written` (migration `0052`) that only its writer reads,
through these routes. Its state is `draft`, `scheduled`, `queued` (still takeable back) or `sent`
(its `email_messages` row says what became of it). Delivery moves `queued` to `sent` in one guarded update, so a taken-back email is dropped unsent and two racing moves cannot both win. When the queue refuses at once, a draft stays a draft with its
`problem`, and a new email is not kept, since the page still shows what was typed.

## Add an invite

Next to the paper clip, a calendar menu asks for a title, a day, a start and an end time on the company's clock, and an optional place. Attach the invite saves the draft and attaches a generated `invite.ics` through the files route (`POST /api/email/written/:id/files`): a `text/calendar` event (RFC 5545, `METHOD:PUBLISH`), UTC times, values escaped (`src/invite.ts`). A missing field or an end before the start saves nothing.
