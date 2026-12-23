---
title: "@oltrem/email: Write, templates and HTML, addresses, sending, files, Sent"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/email/src/write-page.tsx, written.ts, files.ts, before-send.ts, clean.ts, rich.ts, sanitize.ts]
---

# @oltrem/email: Write, templates and HTML, addresses, sending, files, Sent

> Part of [the @oltrem/email README](../README.md).

## Write, continued

### Templates and HTML

| Part | What it does |
| --- | --- |
| The template picker | One select in the tools row (letters first, then the most used); Use posts the form as it is (`?intent=template`), so nothing typed is lost. `?template=<id>` opens Write with one picked. A code template is locked without `email.write.code` |
| A letter | Its subject and words fill an empty box, or replace the last letter's unchanged words; typed words are kept above. **No template** takes unchanged letter words away |
| A design | The message goes in its message place with the signature; no message place, no box |
| Fields | `{{first_name}}`, `{{last_name}}`, `{{name}}`, `{{email}}` come from each recipient; other fields are lines to fill (`field.<name>`, 300 characters, 30 at most); unnamed fields drop; values are escaped |
| Write in HTML | With `email.write.code` at the company: Words or HTML. HTML is cleaned by `sanitizeEmailHtml` and its text copy read out of it. `<style>` rules are written onto each tag (`inlineStyles`; `@media` stays), since many mail apps read only a tag's own style. A whole pasted email (`isDocument`) goes as its own page |
| The composer's HTML | `POST /write` and `/written` take `editor: 'rich'` with `format: 'html'`, for anyone who may send everyday mail. `cleanRich` keeps only the composer's tags (lines, text styles, lists, quotes, headings, links, pictures, a rule) and a few looks |
| Preview | Words: the composer shows them as they will look. A template or HTML: **Preview** saves the draft and shows `GET /written/:id/preview`, under a policy that runs nothing. **Seen as** switches between Phone, Desktop and Dark mode (`?dark=1`), as on a template's Preview; a prefilled Write from the CRM previews the same way |
| Save as template | Subject and words become a new letter (words only, never HTML); the email stays a draft |

### Addresses, sending and Sent

| Part | What it does |
| --- | --- |
| From | Addresses the person may use (`email.senders.use` at the address's place), defaults first, in a dropdown (`ui-drop`) ending with **Another address…** (`?intent=add-from`, `POST /senders/own`). With none, the page sends them to Senders |
| To, Cc, Bcc | Commas, semicolons or lines, bare or `Name <address>` (`readAddresses`); chips with the script (red when not an address), pasted lists split, repeats folded. 50 people at most (`WRITE_RECIPIENTS`; more: a campaign). One email goes to all of To, Cc and Bcc; **Send separately to each person** (`separate`) sends each their own with their own fields. Do-not-mail people are dropped just before sending and `last_error` says how many (M-4); the hourly limit counts recipients. Suggestions come from the last 100 emails sent |
| The message | Plain words with `**bold**`, `_italic_` and `- ` lists; https addresses become links. Sent as HTML (`writtenHtml`, all escaped) and text under `email.written` |
| Sending | `POST /write` checks the address and queues as any message (lease, failover, reports). Audited `email.write` with the count, never the words. One journal row before it leaves (M-1); separate emails are one message each, the others keyed `<key>.<n>`: the request queues the first, `email.copies` the rest, three each |
| Undo | It waits `UNDO_SECONDS` (10) or `email.undo_seconds` (5 to 30). The sheet closes into a toast with Undo, counting down the real wait. Undo (`POST /written/:id/undo`, audited `email.unsend`) reopens it as a draft; Sent has it too (`/email/sent?intent=undo`). Once a service was asked: `KIT-E-1511`; one only held (`waiting`) can still be undone |
| Drafts | `POST /written` keeps what is typed; saves itself at most every 20 s and before leaving (`?intent=autosave`), when changed, unaudited; Send waits for a save. Email, Drafts lists them |
| Files | **Attach a file** saves the draft and attaches (`?intent=attach`); a chip takes one off. 10 files, attached up to 10 MB together (`FILES_MAX`, `FILES_MAX_BYTES`) or what the services here carry; the rest, up to 95 MB (`DOWNLOAD_MAX_BYTES`), go as 30-day links (`asLinks`, `DOWNLOAD_DAYS`). Kinds in `FILE_TYPES`, by first bytes too, else `KIT-E-1512`. Write reaches 60 people an hour a person (`email.hourly_limit`). Under `mail/attachments/`; a day-long link each (`FILE_LINK_HOURS`, `GET /hooks/email/files/<token>`) that Brevo, Resend and others fetch; for the rest the send reads the bytes from the bucket (`attachmentBytes`: 5 MB, 2 MB by SMTP or Gmail). Cloudflare's route: none. `email.files` removes a deleted email's within the hour |
| Before it goes | `before-send.ts` asks once about an address one slip from a big free service (`likelyAddress`), a file named but none attached, an email that reads like a promotion (`promotionSigns`) a picture with no description, or a link that goes nowhere. **Correct and send** (`fix=1`) or **Send anyway** posts with `?sure=1`. No query, no provider call |
| Leaving | The form is `data-keep-typed`: once typed, leaving asks first; sending or saving does not |
| Sent | Email, Sent lists Write's emails from the moment Send is pressed, each with its outcome in a word (Undo window to Marked as spam). It refreshes itself (`data-live`): 5 s in the Undo window or handing over, 30 s while waiting. One opens with its people, words and timeline, **Forward** and **Send again** |
| Signature | One per sender address (migration `0053`): words with the same marks, the composer's HTML, or pasted HTML code, cleaned and kept behind `SIGNATURE_HTML` (`keptSignature`), 20,000 characters. It goes under the message; Forward and Send again leave it off. Empty: the company's (`email.company_signature`) |
| Compose sheet | `/email/write` opens as a sheet over any Email page (`compose.js`, from `GET /hooks/email/ui/:version/:file`): bottom right on a computer, full screen on a phone, **c** opens it; without the script the button goes to the page. Discard deletes the draft; the state reads "Saved 9:58 AM" in the company zone |
| Quick replies | `/` in the words opens the quick replies, filtered as you type (`GET /quick-replies`, cached a minute). Command menu: Ctrl or Cmd+K, folders, labels, and `/api/mail/search` and `/api/campaigns/search` from two letters, after 200 ms |
| Forward | A sent email's files are copied to the new draft (`POST /written/:id/files/copy`, the author's own) |
| Send later | A day and time on the company's clock (UTC when none), a minute to a year ahead. `email.written` queues each within 15 minutes of its time, the queue carrying on from the first (`email.later`), checking the author may still send and the hourly limit; if not, a draft saying why. Replies too. Cut off before the queue had it (10 minutes, `LOST_AFTER_MS`): sent once under its key; one from Compose is a draft again. Drafts, Scheduled lists them; Take back: a draft |
