---
title: "@oltrem/mail: The inbox"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/mail/src/arrival.ts, inbox.ts, module.ts, reader]
---

# @oltrem/mail: The inbox

> Part of [the @oltrem/mail README](../README.md).

## The inbox

| Part | How |
|---|---|
| A mailbox | a row (`hello` on the Email Routing domain), at a location, with its own routing rule in Cloudflare to this Worker; off disables the rule and refuses its mail; a rule the key may not make is retried by `mail.soon`, its dashboard step shown |
| Arrival | `receive`: an address that is not a live mailbox is refused (`setReject`); a blocked sender or domain is dropped and counted; the whole message goes to the bucket at `mail/inbox/<id>.eml`, the first 128 KB to postal-mime; one batch writes the rows; on failure the stored copy is taken back and the message goes to the forwarding address (problem recorded), else the sender's server retries; a forwarding copy goes when set |
| Forwarding | Cloudflare emails a forwarding address a verify link (it forwards only to verified ones); `forward` is `waiting` until pressed (read every five minutes for a day), then `verified`; `unknown` with why when Cloudflare could not be asked |
| Conversations | joined by In-Reply-To and References (last 20 ids), else subject and correspondent in 30 days; a repeated Message-ID is kept once |
| Checks | SPF, DKIM, DMARC only from Cloudflare's own first Authentication-Results header; a 0-10 score from them and a sender name that is another domain's address |
| Rules | when the sender, subject or a recipient contains words: archive, mark read, label, spam, or assign to a person (`label` holds the principal id; they must read every mailbox the rule covers, never all mailboxes); per mailbox or every one, with how often each matched |
| Updates | mail from a list or a machine (List-Id, List-Unsubscribe, Precedence bulk or list, Auto-Submitted other than `no`), a no-reply address or a DMARC report (`src/machine.ts`; never due a reply or copied on; `mail.soon` reads it for Deliverability when its sender passed DMARC), or a sender marked Updates, goes to Updates on arrival, out of the inbox and its unread count; Move to Inbox or to Updates moves all of the sender's conversations and is remembered (`mail_senders`) |
| Unsubscribe | List-Unsubscribe believed only when Cloudflare's DMARC passed, https only on a named host and usual port; with List-Unsubscribe-Post (RFC 8058) the portal POSTs `List-Unsubscribe=One-Click` (10 s, no redirects; only a 2xx is a yes), records when and moves the sender to Updates; else their page or mailto is offered |
| Automatic reply | per mailbox (`PUT .../mailboxes/:id/auto-reply`, `mail.inbox.manage`): on or off, a subject (empty answers `Re:` theirs), words, and first and last day on the company's clock. Sent after the message is kept, at most once a sender in four days (`mail_senders.auto_replied_at`), never to a list, machine, no-reply, mailer-daemon or notifications address, the mailbox, spam, or an unproven From (DMARC pass, or SPF pass for the From's domain); a failure shows on the mailbox and System health, never failing delivery. `Auto-Submitted: auto-replied` (RFC 3834); mail with `Auto-Submitted` not `no`, `Precedence` bulk, list or junk, a `List-Id` or a null return path is never answered |
| No answer yet | a reply starts a wait (`waiting_since`), their answer ends it; after three days the hourly `mail.inbox` job lifts it to the top once (`nudged`), "No answer yet"; never spam, muted or snoozed |
| Remind me if no reply | the reply box offers In 1, 3 or 7 days (`remind`): the conversation is snoozed that long, their answer ends it; else `mail.soon` brings it back on top, unread, "No answer yet" (`nudged`), so the three-day nudge skips it |
| Snooze, mute, sweep | snooze: three hours, or 8 AM tomorrow, on Monday or a day within a year (`email.timeZone`), then back on top, unread; new mail wakes it. Mute: archived until Unmute. Archive all from sender: their mail, and for a manager an archive rule (`RULES_MAX` 50) |
| Search | an FTS5 index over the first 8 KB of each message's text; `src/search.ts` reads: `from:`, `to:`, `subject:`, `label:`, `has:file`, `is:unread\|read\|starred`, `before:` and `after:` a day, `in:` a box, `assigned:` (shown; searched as a word); at most 8 words of 80 characters; a key it cannot read stays a word. |
| The list | `GET /email` is drawn in the browser (the kit's `KeptPage`) from `GET /email/model` (`src/inbox-model.ts`: rows, counts, views, chips and the search options' fields in `find`, five mail reads; each row's `at` is its newest message's time, `last` its place in the order; `tomorrow` is the first day to snooze to; a mailbox's unread and updates counts stop at 100, said as 99+), in the way a person chose (`src/inbox-ways.tsx`: Who waits). Only mailboxes the person reads count; times are in the company zone. The server draws the Board and Newsletters and senders (`?box=updates&part=senders`) |
| Filing | the list's presses, Undo, swipes and keys are the way's (the kit's). `?part=links&ids=` gives the rows' records and steps as JSON; `src/reader/keys.js` holds the conversation's and Board's keys |
| Reading | the Worker passes the stored copy along unread (the first 256 KB, all with `whole=1`, always a download); the phone reads it with the reader script, from the hook `GET /hooks/mail/reader/<version>/<file>` (postal-mime, DOMPurify and `src/reader/`, built into `src/generated/reader.ts` by `pnpm docs:build`) into a frame that never runs a script |
| Replying | `POST .../reply` writes through email's Write from the mailbox's own address, added as a sender the first time at the mailbox's own location so those who may reply there may send from it, with In-Reply-To and References; a reply undone leaves it. `mode` is `reply`, `all` or `forward` (`forwardTo`, 1 to 10 addresses): reply all copies the other To and Cc (not the mailbox's own addresses, 20 at most); `quote` adds the quoted history whole (`src/quote.ts`); a forward carries its own block, no thread headers, no waiting clock and no remind; `later` (`{ day, time }`) schedules it and `draftId` sends a draft's files |
| Stars and labels | a star (migration `1016`) for the whole team (`mail_threads.starred`); labels put on by a person or a rule, kept space-separated, lower-case with dashes (`labelName`), each with a colour from core-ui's `LABEL_COLORS` in `mail_labels`; a rename follows onto every conversation and rule, a removal takes it off them all |
| Room | `GET /api/mail/inbox/usage`: messages, stored bytes and an estimate of the rows, from the mailboxes' running totals (`messages`, `stored_bytes`; no message is read). `GET /api/mail/inbox/room` gives the left pane's Mail storage gauge (`{ storedBytes }`) the same way |

| Route | Capability | What it does |
|---|---|---|
| `GET /api/mail/inbox/mailboxes` | `mail.inbox.read` | the mailboxes the person may read or manage, the domain, where a new one may go, and whether the inbox is offered |
| `POST /api/mail/inbox/mailboxes` | `mail.inbox.manage` | add one (`local`, `name`, `scopeId`, `forwardTo`), its routing rule and, if possible, sender address |
| `PATCH /api/mail/inbox/mailboxes/:id` | `mail.inbox.read`; the mailbox's manager, or for `delivery` alone its owner | its name, location, forwarding address, `live`, `shareWith`, `lateTo`, or `delivery` (`personal`, `portal`, `both`) |
| `PUT /api/mail/inbox/mailboxes/:id/auto-reply` | `mail.inbox.manage` | its automatic reply (`on`, `subject`, `body`, `from`, `until` as `2026-12-24`) |
| `DELETE /api/mail/inbox/mailboxes/:id` | `mail.inbox.manage` | delete an empty one and its rule |
| `GET /api/mail/inbox` | `mail.inbox.read` | conversations, 50 a page (`mailbox`, `box` of inbox, updates, assigned, snoozed, archived, spam, all or starred, `label`, `q`, `before`; `board=1` adds `done`, the Done count) |
| `GET /api/mail/inbox/model`, `/model/stamp` | `mail.inbox.read` | what the list's model is made of; a mark that changes when anything the model shows does |
| `GET /api/mail/inbox/threads/:id` | `mail.inbox.read` | one conversation: messages (our replies with their whole `text`), `sender.unsubscribe`, `timeZone`, the sender `check`, `notes`, `assigneeName` |
| `GET /api/mail/inbox/threads/:id/words` | `mail.inbox.read` | the same for an assistant: who wrote what and when, newest first and whole (6,000 characters), `cut` where there is more |
| `GET /api/mail/inbox/threads/:id/contact` | `mail.inbox.read` | the side panel: `person`, `deal`, `booking`, `quote`, `invoice` from the `contact` hook (null when absent or unreadable), `email` (consent, topics, 30 days' sent and replies) from Mail, `notes`; reads only, at most 8 |
| `GET /api/mail/inbox/messages/:id/raw` | `mail.inbox.read` | the stored copy (`whole=1` for all of it) |
| `POST /api/mail/inbox/mark` | `mail.inbox.read` | the filing presses (read, unread, archive, inbox, snooze, unsnooze, mute, unmute, star, unstar, label, unlabel, the team's `assign` with `assignee` (empty unassigns), `open`, `waiting`, `done`), up to 100 conversations; answers `changed`, `ids` (those really altered) and a snooze's `until`; its audit rows are shared (`repeats`: one a person every few minutes) |
| `GET /api/mail/inbox/summary` | `mail.inbox.read` | the left pane and the tabs in one answer: `unread`, `updates` and `assigned` (and `mailboxes`, each one's), `tz` (the company zone), `storedBytes`, `labels`; kept 60 s in the isolate's memory a person, never in KV, forgotten at once by any change through that isolate |
| `POST /api/mail/inbox/actions` | `mail.inbox.read` | every action, one audit row each, and the only way for spam, not spam, updates, people, sweep and block: the `mark` ones too, snooze (`until`: later, tomorrow, week, a day), updates and people (their senders, remembered), sweep, label (made when new), block and `unblock` (both manage: unblock lets the senders write again and takes their conversations out of Spam), for up to 100 conversations; answers as `mark` does, `ids` leaving out mailboxes a block or unblock may not touch |
| `GET /api/mail/inbox/subscriptions` | `mail.inbox.read` | the senders whose list mail is here, busiest first (100), each with whether one press unsubscribes |
| `POST /api/mail/inbox/unsubscribe` | `mail.inbox.manage` | unsubscribe from a sender's list (`email`), moving its conversations to Updates in the mailboxes the person reads: `done`, or the sender's own `https` or `mailto` way |
| `GET /api/mail/inbox/mailboxes/:id/team` | `mail.inbox.read` | the people who read the mailbox (`id`, `name`), for Assign and the Board |
| `GET`, `POST /api/mail/inbox/threads/:id/notes` | `mail.notes.read`; `mail.notes.edit` | internal notes (`note` 1 to 4000 characters, `mentions` ids); the POST answers 201 |
| `POST /api/mail/inbox/threads/:id/task` | `mail.inbox.read`, and the kit's `tasks.manage` | a task at the mailbox's place (`title`, else the subject; `notes`, `assignee` by email, else the person; `dueOn`), a link back in its notes and an internal note here, through `MailAddonDeps.tasks`, once: with no `title` again it answers that task (`made: false`; migration `1048`); `mayTask` says whether to offer it |
| `GET /api/mail/inbox/threads/:id/presence` | `mail.inbox.reply` | the WebSocket upgrade to the conversation's `MailPresence` room; 404 without the `presence` dep, 426 without an upgrade |
| `POST /api/mail/inbox/threads/:id/reply` | `mail.inbox.reply` | answer the latest message (`body`, `all`, `remind` of 1, 3 or 7 days) |
| `GET`, `POST /api/mail/inbox/rules`, `PATCH`, `DELETE .../rules/:id` | read; manage | the rules and blocked senders; add, change, remove a rule (`automate`: automations hear of a team mailbox's new conversation as `mail.arrive`) |
| `POST`, `DELETE /api/mail/inbox/blocked` | `mail.inbox.manage` | block or unblock an address or `@domain` |
| `GET /api/mail/inbox/room`, `/usage` | `mail.inbox.read` | the room (see Room) |
| `GET /api/mail/inbox/labels` | `mail.inbox.read` | the team's labels with their colours: those made, then those only a rule puts on |
| `POST /api/mail/inbox/labels` | `mail.labels.manage` | make a label, or rename one (`was`): a rename follows onto the conversations of the mailboxes the person reads and the rules of those they manage |
| `POST /api/mail/inbox/images` | `mail.inbox.read` | signs the https pictures of a message (at most 40) for the reader's Show images |
| `DELETE /api/mail/inbox/labels/:name` | `mail.inbox.manage` | remove a label from every conversation and rule |

What a page reads (migrations `1030`, `1032`): `mail_threads.box` is generated by the database from `archived`, `spam`, `updates` and `snoozed_until`, and the index `(tenant_id, mailbox_id, box, last_at)` serves each folder. The list asks each readable mailbox for its 51 newest; `snippet`, `who` and `files` sit on the conversation, set on arrival and on a reply. Opening a conversation writes once. A person's conversations are found by `mail_threads_correspondent`, and a search looks at the newest 500 messages that match, by the words' index or date, never every one kept.

Home shows who waits for an answer (30 days; late past the mailbox's hours), the emails a day
and your scheduled ones; search finds mail by its words, a privacy search lists
an address's messages. Saved replies are Write's letter templates: their words are added
under what is typed, with the sender's name filled in.

### The contact hook

`MailAddonDeps.contact?: (env, tenantId, email, session) => Promise<Partial<ContactParts>>` gives
the panel the person and their newest deal, booking, quote and invoice, each only if the session may
read that module, and `add`, where to add a sender the CRM lacks; a throw costs the parts only.
`MailAddonDeps.people` also feeds the sender check.

### Working as a team

Migration `1034` (tables in pages.md):

- **Assign:** `assign` through `mark`, `actions` or a rule; the assignee must read the mailbox (422 else); a rule never replaces an assignee. Whoever is given one by somebody else, or a new one, is told (`notify`). The Assigned folder and tab are the person's own (`summary.assigned`, index `mail_threads_assignee`).
- **Sharing out** (migration `1041`): a team mailbox's `shareWith` (10 people at most) gives each new conversation to the next of them, or to whoever had that sender before; mail with another Reply-To (a website's form) always goes in turn. Spam, updates, archived mail and what a rule assigned are left alone; whoever may no longer read it, or whose own automatic reply runs until a set day, is passed over.
- **Status:** a reply sets `waiting`; their answer, `open`, `inbox` or a rule sets `open`; `done` is `status = done` plus archived, and `open` or `waiting` unarchive it. `board=1` adds the Done count (`mail_threads_done`).
- **Notes:** need `mail.notes.read`. `@first`, `@fullname`, `@emaillocal` or a picked person mentions a reader of the mailbox (never the author or a non-reader); `MailAddonDeps.notify(env, tenantId, principalId, { title, href })` runs once a mention, its failure reported, never failing the note. Contact `notes` shows the newest note's first line.
- **Reply due:** an unanswered open conversation shows, in the list's words and colours, amber "1 h 18 left" once under 3/8 of `reply_target_hours` remain, then red "3 h late" (`replyDue`, `src/reader/team.js`). `lateTo` (migration `1042`; null is off) tells of it once past those hours, hourly: whoever has the conversation, or the people it names (5 at most) for those nobody has.
- **Board** (More, Board; `?layout=board`, a cookie): New, Open, Waiting and Done columns of the inbox; cards drag (phone: tabs) through `mark`, onto a column or a person's chip.
- **Is replying:** `MailPresence` (`src/presence.ts`), a SQLite Durable Object a `tenant:conversation`, relays `typing` and `sent`. A socket opens only when the reply box is used, idles 60 s at most and ends after a minute; "Send anyway?" shows within 2 minutes of another's reply.
- **Reply times** (`GET /api/mail/inbox/reply-times?days=30`, `src/reply-times.ts`): from the first unanswered message to our next one: the middle time, answers within the target, what still waits, and each person's figures for managers. 6,000 messages at most.
