---
title: 'Oltrem Mail: the inbox'
status: approved
owner: vendor
last_verified: 2026-11-26
sources: [modules/mail/src/arrival.ts, inbox.ts, reader/reader.js, Cloudflare docs read 2026-11-02 (email handler, Email Routing, limits; D1 limits), postal-mime and DOMPurify documentation]
---

# Oltrem Mail: the inbox

Why the optional inbox on the business's own domain is built the way it is: arrival inside the
Worker's 10 ms, where each part is kept so the portal's one database never fills, and how a
message is read safely on a phone. Part of [the plan](plan.md), built in phase 4
([the record](../archive/records/2026-11-02-phase-4-inbox.md)). What it does today, its routes,
settings and jobs: [`modules/mail/docs/inbox.md`](../modules/mail/docs/inbox.md) and its README.

## 1. How mail arrives

Cloudflare Email Routing (free, unlimited) hands each message to the Worker's `email` handler.
Cloudflare has already refused mail failing its sender's DMARC policy and mail from blocklisted
servers. **Send a test** on Mailboxes hands a message in the same way on the builder's computer.

1. The mailbox is looked up (one query); an unknown one gets `setReject("Unknown recipient")`.
2. The stream is split with `tee()`: one side goes whole to R2 as `mail/inbox/<id>.eml` through a
   `FixedLengthStream` (R2 needs the length); the other keeps the first 128 KB (`PARSE_BYTES`) for
   postal-mime and is cancelled. A larger message is marked `has_unparsed_attachments`.
3. A blocked sender is dropped and counted; rules and the spam threshold apply; a Message-ID seen
   before is kept once. One `db.batch()` writes the message, its thread and its search words.
4. Kept whole or not at all: a failed batch takes the stored copy back and rethrows, so the
   sender's server tries again (or the mailbox's forwarding address takes it).
5. `kept` (MailAddonDeps), when the portal hands one, is told the plain facts of each message kept
   and each reply sent from the inbox: ids, direction, the other side's addresses (20 at most, the
   mailbox never among them), subject and time. Never a body, never spam; it runs under the
   handler's `waitUntil` and a failure is only reported. The CRM links the conversation to its
   contacts with it. Campaigns and the portal's own messages never pass through the inbox.

The parse took 0.7 ms for 128 KB of HTML on a warm engine (Node 22, 2026-11-02), so arrival stays
inside 10 ms of CPU at any size up to Cloudflare's 25 MiB. Production's figure is still to be read
once a client has mailboxes.

## 2. Where each part is kept

| Kept in | What |
|---|---|
| D1 | Headers, the 200-character snippet, attachment names and sizes, thread links, flags, and an FTS5 index without content over the first 8 KB of text (`SEARCH_BYTES`) |
| R2 | The whole message as received |

Bodies stay out of D1: a free database stops at 500 MB and the inbox shares the portal's one. At
30 KB of HTML and 50 messages a day, bodies would pass 500 MB within a year and stop every write
in the portal. Retention (`mail.inbox.keep_days`) and the health check (past 250 MB of rows or
8 GB of copies) keep both inside the free plan; past 450 MB of rows or 9.5 GB of copies new mail
is refused ("Mailbox full") with a critical alert, and nothing kept is deleted (the owner's choice,
2026-12-20).

## 3. Reading a message

1. The phone fetches the first 256 KB of the stored copy (`READ_BYTES`, an R2 range read), or all
   of it when smaller, so a large HTML invoice shows in full. The Worker checks the person's right
   to the mailbox and passes the bytes along without parsing them.
2. The phone parses them with postal-mime and cleans the HTML with DOMPurify (both load only on the
   Inbox) into the reading frame (section 4).
3. Past 256 KB, or with unread attachments, **Load full message & attachments (X.X MB)** fetches
   the whole copy, so a person sees attachments are there before spending mobile data. An
   attachment cannot be cut out by byte range: its place is known only by reading up to it.
4. Search covers the first 8 KB of each message's text, and the page says so.

## 4. The reading frame

- **Sandbox:** `allow-popups allow-popups-to-escape-sandbox allow-scripts`, and never
  `allow-same-origin` (2026-12-20): the frame is an origin of its own, so nothing in it reaches the
  portal, its cookies or its pages. The one script it runs is ours, a small height handler the
  reader adds after DOMPurify; the frame's policy allows it by its SHA-256 and nothing else
  (`script-src 'sha256-...'`), and DOMPurify strips every script a message carries. Never
  `allow-forms` or `allow-top-navigation`; a test fails the build.
- **Its own policy in `srcdoc`:** `default-src 'none'; style-src 'unsafe-inline'; img-src data:
  blob:; font-src data:; media-src 'none'; form-action 'none'; frame-ancestors 'self'`, with the
  portal's picture proxy added to `img-src` only after **Show images**. Browsers ignore `frame-ancestors`
  in a meta tag; the portal's own header sends it.
- **Links never move the frame:** `<base target="_blank">` is injected and the message's own base
  removed; DOMPurify sets `target="_blank" rel="noopener noreferrer"` on every `<a>`, SVG `<a>` and
  `<area>`, and strips `<form>` and every control. `<meta name="referrer" content="no-referrer">`
  hides the portal's address from senders.
- **Images:** remote ones are blocked by the policy and by DOMPurify moving their addresses aside.
  **Show images** asks the portal to sign the https ones (`POST /api/mail/inbox/images`, at most
  40), and the reader points each at `/hooks/mail/img?u=...&s=...`. That hook fetches an address
  only when its HMAC matches (no open proxy; the key is the portal's own Cloudflare key under a
  context word, so nothing new is stored), only over https on a named host and the usual port, up
  to three redirects each held to the same rules, a PNG, JPEG, GIF, WebP or AVIF of at most 5 MB,
  kept a day in the Cache API (no database, no KV). `http:` pictures never load. A picture
  declared two pixels wide or high or less is a tracking pixel and is dropped, never proxied.
  Inline `cid:` pictures show from the parsed message, flat types only (PNG, JPEG, GIF, WebP,
  AVIF, BMP): an SVG opened from the portal's address would run as the portal.
- **Height:** the frame's handler posts its height to the page, which believes only the frame it
  made and clamps it; a message's frame opens at its last known height, so it does not jump.
  Images and tables get `max-width: 100%`.
- **Trust:** SPF, DKIM and DMARC only from Cloudflare's own `Authentication-Results`, and only
  when it sits above every `Received` header (Cloudflare adds it on top; one below came with the
  message, and the result is then unknown); a link whose words show one
  address and whose target is another is marked.

## 5. Threads

- Arriving mail is filed by `References` and `In-Reply-To` (the last 20 ids), else by the same
  subject (Re: and Fwd: off) and correspondent within 30 days (`SUBJECT_DAYS`).
- Replies carry both headers on every route: References are the answered message's References and
  its Message-ID, so the customer's answer names an id the portal holds.
- Cloudflare and some providers refuse a Message-ID we set, so the portal sets one only where the
  route allows and stores the id the route returns.
- No plus addresses (`sales+t4k9@`): Email Routing passes them on only with subaddressing on, so
  answers would bounce, and the stored ids already thread them. An arriving `+tag` is taken off to
  find the mailbox.

## 6. Mailboxes

A mailbox is a row with its own literal routing rule (at most 200 a domain, `MAILBOXES_MAX`), on
the root as on a subdomain: a catch-all would take mail the business still receives elsewhere. A
rule the key may not make shows its dashboard step and is retried every few minutes in the
mailbox's first hour, hourly after. Who reads and who sends from each mailbox are capabilities.
IMAP is not included: the portal is the mail app.

**People's mailboxes.** While the setting "A mailbox for each person" is on (off by default), the
`mail.people` job makes each active person of the portal a mailbox on the route domain, with its
rule and a test message that proves mail arrives (the message carries a header the inbox reads and
does not keep; it is sent ten minutes after the rule is made, once Cloudflare has spread it, and a
bounced test never puts the address on the do-not-mail list). People keep their address when their name changes, as in Google Workspace. When a
person is deactivated or removed, nothing is deleted: the mailbox goes on receiving and its mail is
kept in the leavers' mailbox. A person's mailbox is private: its owner reads and answers it without
a grant, and nobody else does, whatever their inbox rights, until the person leaves; then those who
manage mailboxes there may read what it kept. The owner never manages it. Mail to an address with no mailbox can be kept in one chosen mailbox instead of refused, and a
mailbox may copy each message to a verified address. Once a day the job reads the zone's rules and
makes missing ones again, and turns the catch-all on only while that mailbox is chosen.
A person's mail goes, by default, to their own sign-in email address and is not kept in the portal: Cloudflare must verify that address first (it emails them a link), and until they press it the mail is kept in the portal and a warning names them. A person, or whoever manages the mailbox, may choose instead the portal's inbox or both, for each mailbox; the setting only decides it for people added later.

The familiar parts (Updates, one-press unsubscribe, snooze, mute, sweep, search words, swipe,
automatic reply, saved replies, No answer yet, stars, labels, quick settings, keys, the storage
gauge) came from [the research on easier mail](../archive/records/2026-11-02-easier-mail.md) and
[on Gmail's style](../archive/records/2026-11-11-gmail-style.md); the module's inbox page says how
each works.
