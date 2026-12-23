---
title: "@oltrem/providers: the definitions"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/providers/src/definition.ts, definitions/, registry.ts]
---

# @oltrem/providers: the definitions

> Part of [the @oltrem/providers README](../README.md).

## What the kit ships

One file a kind in `src/definitions/`, which names every service it holds.

| Kind | What its services do | What to know |
| --- | --- | --- |
| `email` | Send the portal's mail | HTTP or SMTP; delivery reports for most |
| `forwarding` | ImprovMX: aliases and logs | Nothing is sent through it |
| `data` | Read by [`@oltrem/data`](../../data/README.md) | A `data` block names the dialect |
| `analytics` | Read by [`@oltrem/connect`](../../connect/README.md) for `web-report` | Search Console is sign-in only |
| `storage` | S3 with `sigv4` for [`@oltrem/files`](../../files/README.md) | Any S3 service fits |
| `ai` | For [`@oltrem/ai`](../../ai/README.md) | A key spends nothing until its month limit is set in `ai.limits` |
| `sms`, `tasks`, `people` | [One piece of work at a time](work.md): a text, a task on a board, a person on a list or in a CRM | 28 services, all in `transport.work`; `transport.pull` ([`pull-schema.ts`](../src/pull-schema.ts)) reads the people of eight into Contacts, as it does the customers of Stripe, Square, Razorpay, WooCommerce and BigCommerce and the contacts in Resend and Brevo |
| `botcheck` | Turnstile, checked by `createBotCheck` | False on any doubt |
| `payments` | A page to pay on, for [`@oltrem/invoices`](../../invoices/docs/services.md) | All but Stripe in `transport.pay` ([`pay-schema.ts`](../src/pay-schema.ts)) |
| `accounting` | A copy of each invoice and payment, for invoices too | In `transport.books` ([`books-schema.ts`](../src/books-schema.ts)) |
| `tracking` | Where each parcel is, for Shipping | In `transport.track` ([`track-schema.ts`](../src/track-schema.ts)) |
| `incoming` | Who booked, answered or bought elsewhere, for the CRM | In `transport.arrive` ([`arrive-schema.ts`](../src/arrive-schema.ts)); only read |
| `signing` | A quote signed online | In `transport.sign` ([`sign-schema.ts`](../src/sign-schema.ts)): how a paper is sent, read, kept and called off; `place: line` signs on our line, `own` on the service's page |

Each is written from the provider's public reference; nothing is guessed, a fingerprint least of all.

The routes, held by whoever runs email, never make, list or touch a `data`, `analytics`, `storage`,
`payments` or `accounting` connection (404), so `providers.manage` cannot replace a client's database or bucket. Data
guides ask for the smallest key. `SIGN_IN_FIELDS` names the secret fields a sign-in fills, never typed
in a form and refused when posted. Resend signs in too: its fields marked `signIn` are left off every
form, its `token` stands in for the key, and `open` renews it when it ends within a minute.

## What a definition holds

| Part | What it says |
| --- | --- |
| Transport | Most email definitions use the HTTP template engine: a base URL, a send template with `{{secret.x}}`, `{{config.x}}` and `{{message.x}}` (a `$each`/`$as` pair maps a list), a JSON or form body, where the id is read. Four use the SMTP client |
| Copies | Every HTTP definition but Sender's sends `cc` and `bcc` in its own field (`{{message.cc}}`, `{{message.ccList}}`); SMTP writes `Cc` and never `Bcc` |
| Auth | `bearer`, `basic`, `api-key-header`, `sigv4`, `smtp-plain`, `none` |
| `about`, `countries` | A few everyday words the search reads (`definitions/about.ts`); `countries` only for one that works nowhere else |
| Fields | What a person pastes and which are secret; `wrong` refuses values surely misplaced; `optional` ones (the webhook keys) may be left out; `pattern` matched whole before any call, on at most `PATTERN_VALUE_MAX` (500) characters |
| Recipe | Where to make the key, its scopes, test and rotation, what stops without it, and a `guide` (`src/definitions/guides.ts`): the dashboard steps, linked and dated |
| Webhooks | The signature scheme and the paths of event type, id, recipient, time and reason, with the map to the kit's nine kinds. A path may be a list, the first that holds something read. An entry may say `permanent`, `automatic` or `unless` (reports of it to pass over); a `severity` path reads for-good from the report; `eventsPath` where events sit in an object (Mailtrap) |
| `domains` | `create`, `read`, `verify` (method, path, body with `{{domain.name}}`, `{{domain.id}}`), `idPath`, the verified path and values, and the records' paths and found values. Resend and Brevo |
| `identities` | Up to three lists of what the account may send from (`itemsPath`, `namePath` with `*@domain`, `okPath` and `ok`, the display name), `needs`, and `auth: false` with `headers` for a second key. Resend, Brevo, SendGrid, Postmark, Mailgun, SES, Mailjet, SMTP2GO |
| `status` | The provider's status page (`https://` host, `/api/v2/status.json`) for System status's Service status: Resend, Brevo, Mailgun, Mailjet, SMTP2GO |
| `identityField`, `allowance` | The one address a sign-in sends from, and a `day` limit the portal counts itself. Gmail |
| `batch`, `usage`, `testInbox`, `probe.ready`, `alwaysTracks` | See [the adapters](routes.md#the-adapters) |

A definition whose address is built from a field must put a `pattern` on it, so a key is never sent
elsewhere; the host is also pinned in the seal.

## Providers with limits

| | What differs |
| --- | --- |
| Sender | One recipient a message (`oneRecipient`): more, or a copy, is refused before any call and fails over, or uses the relay. No published webhook signature, allowance or domain API |
| Mailjet | The `MessageUUID` kept; unsigned reports matched by `Message_GUID`; no allowance |
| Mailtrap | No probe (the canary is the test); no allowance; its identities need an account number no field holds |
| Gmail | Sign-in only; base64url MIME (`body: 'mime'`); empty-send probe; from `who`; 500 a day |
| Maileroo | No probe: a sending key reads nothing; a failed report is for good |
| Zoho CPaaS | A `host` field names the account's data centre; no probe, no delivered report; `send.noBulk` refuses newsletters, as its rules do |
| SMTP2GO | A 200 counts only while `data.failed` is 0 (`send.acceptedWhen`); unsigned reports by `email_id`; the month's cycle as allowance |

## The contract

`defineProvider` checks a definition where it is written, and a client's through the route alike;
`definitionProblems` lists what is wrong, with its path. `test/definitions.test.ts` checks the kit's own. It
refuses: a misshapen id or field name, a non-`https` base URL, a port other than 465 or 587, SMTP
with an HTTP auth scheme, `api-key-header` without its header, `sigv4` without its service, a
repeated field, a `data` block on another kind (or none on `data`), a bad or slow `pattern`, a data,
analytics or storage address field without one, an unknown event, a signature without its key field,
`hmac-body` without its header, and report steps without a webhook.
