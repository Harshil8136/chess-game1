---
title: 'Oltrem Mail: the inbox'
status: approved
owner: vendor
last_verified: 2026-11-26
sources: [modules/mail/src/arrival.ts, inbox.ts, reader/reader.js, Cloudflare docs read 2026-11-02 (email handler, Email Routing, limits; D1 limits), postal-mime and DOMPurify documentation]
---

# Oltrem Mail: the inbox

Why the optional inbox on the business's own domain is built as it is: arrival inside the
Worker's 10 ms, where each part is kept so the one database never fills, and how a message is
read safely on a phone. Part of [the plan](plan.md), built in phase 4
([the record](../archive/records/2026-11-02-phase-4-inbox.md)). Today's behaviour, routes, settings and jobs: [`modules/mail/docs/inbox.md`](../modules/mail/docs/inbox.md) and its README.

## 1. How mail arrives

Cloudflare Email Routing (free, unlimited) hands each message to the Worker's `email` handler,
having refused mail that fails its sender's DMARC policy or comes from blocklisted servers
(**Send a test** does the same locally).

1. The mailbox is looked up (one query); an unknown one gets `setReject("Unknown recipient")`.
2. The stream is split with `tee()`: one side goes whole to R2 as `mail/inbox/<id>.eml` through a
   `FixedLengthStream` (R2 needs the length); the other keeps the first 128 KB (`PARSE_BYTES`) for
   postal-mime and is cancelled. A larger message is marked `has_unparsed_attachments`.
3. A blocked sender is dropped and counted; rules and the spam threshold apply; a Message-ID seen
   before is kept once. One batch writes the message, thread and search words.
4. Kept whole or not at all: a failed batch takes the stored copy back and rethrows, so the sender's
   server tries again (or the forwarding address takes it).
5. `kept` (MailAddonDeps), when handed one, is told the plain facts of each message kept
   and reply sent: ids, direction, the other side's addresses (20 at most), subject, time.
   A scheduled reply is told when it leaves. Never a body, spam or failed DMARC.
6. A rule may start automations (`mail.arrive`; `starts.ts`): a team mailbox's new conversation from
   a proven sender, once an email, 50 a sender and 200 in all a day; never a machine's mail within
   an hour of ours to its domain. The audit entry names the rule and mailbox, not the sender.
7. A conversation moved to another team mailbox (`move`, 500 messages at most) keeps the answers to
   its old address (`moved_from`), and its assignee if they read the new one.

## 2. Where each part is kept

| Kept in | What |
|---|---|
| D1 | Headers, the 200-character snippet, attachment names and sizes, thread links, flags, a contentless FTS5 index of the first 8 KB of text (`SEARCH_BYTES`; `rebuildSearch` remakes it) |
| R2 | The whole message as received |

Bodies stay out of D1: they would fill it within a year. Retention (`mail.inbox.keep_days`)
and the health check (past 250 MB of rows or 8 GB of copies) keep both inside the free plan; past 450 MB of rows or 9.5 GB of copies new mail
is refused ("Mailbox full") with a critical alert; nothing kept is deleted (the owner's choice). A flood that nearly uses the day's writes waits in `mail/held/` (no mailbox by then, or unreadable: `mail/unclaimed/`).

## 3. Reading a message

1. The phone fetches the first 256 KB of the stored copy (`READ_BYTES`, an R2 range read). The Worker checks the person's right
   to the mailbox and passes the bytes along unparsed.
2. The phone parses them with postal-mime and cleans the HTML with DOMPurify (both load only on the
   Inbox) into the reading frame (section 4).
3. Past 256 KB, or with unread attachments, **Load full message & attachments (X.X MB)** fetches
   the whole copy.
4. Search covers the first 8 KB of each message's text; the page says so.

## 4. The reading frame

- **Sandbox:** `allow-popups allow-popups-to-escape-sandbox allow-scripts`, never
  `allow-same-origin`, `allow-forms` or `allow-top-navigation` (a test holds it): the frame is an
  origin of its own. Its one script is ours, `height.js`, named by address (a `srcdoc` frame keeps
  the portal's no-inline policy too); only it may be read cross-origin. DOMPurify strips every
  script a message carries. Pages start the reader with `boot.js`, never inline.
- **Its own policy in `srcdoc`:** `default-src 'none'`, height.js, inline styles, data: and blob:
  pictures, no forms; the picture proxy only after **Show images**.
- **Links never move the frame:** `<base target="_blank">` is injected and the message's own base
  removed; DOMPurify sets `target="_blank" rel="noopener noreferrer"` on every link and strips
  `<form>` and every control; `no-referrer` hides the portal's address.
- **Images:** remote ones are blocked by the policy and by DOMPurify. **Show images** has the
  portal sign the https ones (`POST /api/mail/inbox/images`, 40 at most) and the reader points each
  at `/hooks/mail/img?u=...&s=...`: a signed address only (no open proxy; 7 days), https on a named host and
  the usual port, three redirects at most, a PNG, JPEG, GIF, WebP or AVIF of 5 MB at most, a day in the Cache API; 60 fetches a minute an isolate, then 429. A picture of two pixels or less is never proxied. Inline `cid:` pictures show from the parsed message, never as SVG.
- **Height:** the frame posts its height to the page, which believes only the frame it made and
  clamps it; a frame opens at its last known height (localStorage, 200 messages). Images and tables get `max-width: 100%`.
- **Trust:** SPF, DKIM and DMARC only from Cloudflare's own `Authentication-Results`, and only
  when it sits above every `Received` header (else the result is unknown).

## 4b. The reading pane

"2 of 5" with Newer and Older link to the list's neighbours. The **sender check**
(`src/sender-check.ts`), one line above the newest message, is red for a failed DMARC, a portal
or company name on a foreign address, or a domain that only looks like the company's or like one
this mailbox wrote to lately; amber for a first or an unproven one; green for Verified. A
link whose words are another host's address gets a red line. Dark mode keeps a message without a background on
the portal's colours and one with a background on a light card. Quoted text folds behind
**•••**. Show images is kept per sender in this browser.

## 5. Threads

- Arriving mail is filed by `References` and `In-Reply-To` (the last 20 ids), else by subject
  (Re: and Fwd: off) and correspondent within 30 days (`SUBJECT_DAYS`), if DMARC, or SPF for the From, passed.
- Replies carry both headers on every route: References are the answered message's References and
  its Message-ID, so the customer's answer names an id the portal holds.
- Some routes refuse a Message-ID we set, so the portal sets one only where the route allows and
  stores the id the route returns.
- No plus addresses (`sales+t4k9@`): Email Routing passes them on only with subaddressing on, so
  answers would bounce, and stored ids already thread them. An arriving `+tag` is taken off to find
  the mailbox.
- A conversation shows its latest 200 messages. A reply that could not go stays with its reason and opens it again
  (`followWritten`). The same reply pressed again within ten minutes
  sends nothing.

## 6. Mailboxes

A mailbox is a row with its own literal routing rule (at most 200 a domain, `MAILBOXES_MAX`), on
the root as on a subdomain: a catch-all would take mail the business still receives elsewhere. A
rule the key may not make shows its dashboard step and is retried every few minutes in the first
hour, hourly after. Who reads and who sends from each mailbox are capabilities. No IMAP: the portal
is the mail app.

**People's mailboxes.** While the setting "A mailbox for each person" is on (off by default), the
`mail.people` job makes each active person of the portal a mailbox on the route domain, with its
rule and a test message that proves mail arrives (the message carries a header the inbox reads and
does not keep; it goes ten minutes after the rule is made, and a bounced test never puts the
address on the do-not-mail list). People keep their address when their name changes. When a
person is deactivated or removed, nothing is deleted: the mailbox goes on receiving and its mail is
kept in the leavers' mailbox; arrival checks the list before any forward to them. A person's mailbox is private: its owner reads and answers it without
a grant, and nobody else reads it, sends from it or copies it elsewhere, until the person leaves; then those who
manage mailboxes there read what it kept. The owner never manages it. Mail to an address with no mailbox can be kept in one chosen mailbox, not refused; a
team mailbox may copy each message to a verified address. Daily the job makes the zone's missing
rules again, and turns the catch-all on only while that mailbox is chosen.
A person's mail goes by default to their own sign-in address, not kept in the portal: Cloudflare must verify it first by an emailed link; until then the mail is kept here and a warning names them. They, or whoever manages the mailbox, may choose the portal's inbox or both; the setting decides only for people added later.

## 7. Working as a team

Assignee, status, internal notes, the first-reply clock and the Board cost the list nothing (51
rows a mailbox, one summary statement; a conversation adds one small notes read). "Is replying" is
one SQLite Durable Object a conversation, opened only when the reply box is used (one request a
socket, under the free plan's 2,000 a day), holding nothing. How each works:
[`modules/mail/docs/inbox.md`](../modules/mail/docs/inbox.md).

The familiar parts came from [the research on easier mail](../archive/records/2026-11-02-easier-mail.md) and
[on Gmail's style](../archive/records/2026-11-11-gmail-style.md); the module's inbox page says how
each works.
