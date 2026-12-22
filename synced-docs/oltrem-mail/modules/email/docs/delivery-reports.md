---
title: "@oltrem/email: delivery reports, the do-not-mail list, health, personal data"
status: living
owner: vendor
last_verified: 2026-12-12
sources: [modules/email/src/email/, reports.ts, lists.ts]
---

# @oltrem/email: delivery reports, the do-not-mail list, health, personal data

> Part of [the @oltrem/email README](../README.md).

## Delivery reports

Each email instance has a public address, `POST /hooks/email/<instance>/<token>`, let through by
the client's Access door. The token is made when the key is first pasted, sealed with it and kept
across new keys. A report is checked in this order (2026-12-20): the SHA-256 of the token against the one kept in the
instance's plain config (`_hook_sha256`), before the credential is read or decrypted; then the
credential is opened and the token compared in constant time (a hook made before has no hash yet:
it takes this path once and keeps the hash, which a new key clears and the next report puts back);
then the provider's signature (`@oltrem/providers`). Brevo, Mailjet and SMTP2GO sign nothing: when
the request carries an `Authorization` header, basic (the password) or bearer, it must hold the
token too; Mailjet is registered with `portal:<token>@` in the address and Brevo with its webhook
`auth` bearer token, and an address with neither keeps working. Brevo's published sending ranges
are not checked: the codebase holds no list. Mailtrap signs only the body, so a caught report
verifies for ever: an `event_id` seen in the last 24 hours is dropped (the last 1,000, per isolate;
no KV, which mail never writes, M-3), so the replay of a bounce is not a second record. An SNS
subscription is confirmed at the AWS address the verified message names. SendGrid's suffixed ids
match by prefix; an event the provider's map does not name is counted as ignored.

Each report is one write on its message, which keeps milestones, not a row per event:

- **The outcome:** delivered, deferred, bounced or refused, with its time, the provider's words
  (`reason`) and `permanent` (1 for good). One for good is never replaced.
- **The kind of bounce (2026-12-11):** not stored; `bounceKind` (`src/bounce.ts`) reads it from the
  stored outcome, `permanent` and `reason`, and Write's delivery story says it in words. The
  status code decides first (`5.7.x` or any policy, spam or reputation words: **blocked**;
  `4.x.x` or `5.2.x`, a full mailbox, a busy server: **soft**; `5.1.x`, an address that does not
  exist: **hard**), then the words, then `permanent`. Only `permanent` still decides the
  do-not-mail list (a bounce or refusal for good, or three soft bounces in 30 days), so the kind
  changes no behaviour.
- **The first times:** the first open by a person, by a machine (Brevo's `proxy_open`, Apple's
  proxy, never counted as a reader), the first click, the spam report and the unsubscribe.

| Answer | When |
| --- | --- |
| 200 `{ recorded, ignored }` | checked; `recorded` events kept |
| 200 `{ subscribed: true }` | an SNS subscription confirmed |
| 401 `KIT-E-1409` | the token or signature does not match, or the signing field is not set |
| 404 `KIT-E-0404` | no email instance has that id |

## The do-not-mail list

`email_donotmail`, one lower-case row an address, read by `deliver` before every send.

| Reason | Stops | Put there by |
| --- | --- | --- |
| `bounced` | every message | a bounce for good, or three soft bounces in 30 days (`email_softbounces`) |
| `refused` | every message | the provider refusing the address for good (an address that does not exist) |
| `complained` | bulk only | a spam report |
| `unsubscribed` | bulk only, or all with **Every email** | the person (`@oltrem/campaigns`), who alone may undo it (**Mail me again**) |
| `manual` | bulk only | a person in the portal |
| `not a real mailbox` | all | not stored: `.invalid`, `.test`, `.localhost` |

A report lists only an address its message went to, so a forged one bars nobody. One naming nobody
means the single recipient; on a message to several it lists nobody (Resend and SES name only
recipients). An unsubscribe or a spam report stops marketing only (2026-12-20): invoices, bookings, quotes and sign-in mail still go, and the person's `email_consent` row is withdrawn (with a log line). Only a hard bounce lists every message. A refusal for policy or reputation (5.7.x) lists nobody and raises an alert. A message with every
address barred fails at once with the reason; with some, the rest are sent and `last_error` notes
it. Callers mark bulk mail with `bulk: true`.

Leaving one saved list is a mark in `email_list_left`, not this list: the person stays, shown as
never mailed with "left this list" (`LEFT_WORD`), and an import does not bring them back.

## Health

| Check | Warn | Fail |
| --- | --- | --- |
| `email.sending` | a message waits for a provider, failed in the last day, or stopped mid-send | one waits for a retry after every provider refused it |
| `email.quota` (hourly) | an instance at its last tenth (or, if only "left" is known, none) | a provider says none left |
| `email.domains` | a passing domain now fails, one added over a day ago never passed, or replies to a sender address bounce | |
| `email.kinds` | a kind's pick was removed or is bulk-only | |
| `email.ready` | a [Ready to send](bulk-mails-pipe.md#ready-to-send) check may cost mail | one stops every email |

Two failures in a row open a problem (`@oltrem/core-health`). Sending never waits on `email.quota`.

## Personal data

After the keep period (`email.keep_months`, 13) `email.anonymise` (hourly while more wait, or
monthly; 500 rows a run, from the mark in the file `mail/state/anonymise.json` on) replaces the
addresses in a finished message's `recipients`, `last_error` and `reason` with `hmac:<32 hex>`, an HMAC-SHA-256 of the lower-case address under the key the client
already gives the providers (`hashKey` option, no new secret). Without that key it keeps every
address. A message not mailed for the do-not-mail list says how many people and why, never who, and
a mailbox's `problem` holds no outside sender's address. `email_written` (Sent's text)
and the daily counts are not part of this yet.

For a privacy request (`personal`): each message to the address (template, state, last event,
outcome, first open, click, spam report, unsubscribe, when sent), its do-not-mail row, the saved
lists it is on (name, merge fields, reason, who added it, `leftAt`), and each Write email to it
(subject, state). Message text is not kept, except Write's words in `email_written` for the writer;
an email's files go within the hour of its deletion.

## Not built yet

- Filling a list from the customers module.
- The domain calls follow Resend's and Brevo's references, untested against live accounts;
  Resend's "domain is not verified" words are matched as documented.
- A client's generated Modules page lists routes, not public hooks.
