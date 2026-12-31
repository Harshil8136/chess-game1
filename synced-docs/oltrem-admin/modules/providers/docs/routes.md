---
title: "@oltrem/providers: routes, the adapters"
status: living
owner: vendor
last_verified: 2026-12-19
sources: [modules/providers/src/module.ts, adapters/]
---

# @oltrem/providers: routes, the adapters

> Part of [the @oltrem/providers README](../README.md).

## Routes

Under `/api/providers`, on bit plane 2: `providers.read`, `providers.manage` (admin;
instances and their keys) and `providers.definitions` (admin, the Vendor's floor: no
role carries it, since a definition says where a key is sent). Write routes are read at the company.

| Route | Needs | What it does |
|---|---|---|
| `GET /definitions` | read | Every definition, the kit's and the client's, with fields and recipe; `brief=1` for a list: also what each does and the reader's country |
| `POST /wishes` | read | A service somebody looked for and is not here: told to the client's Vendor and Owners through `tell` |
| `GET /definitions/:id` | read | One definition by id, with `sees`: what the service is given and gives back |
| `PUT /definitions/:id`, `DELETE /definitions/:id` | definitions | The client's own or its change to the kit's, checked, as a row; removing the row brings the kit's back (`KIT-E-1406` with no row) |
| `GET /instances?kind=&elsewhere=1`, `GET /instances/:id` | read | Instances with status, failover order, config and whether a credential is set (named columns; the sealed key stays in the database); never a data connection, bucket or analytics app, but `elsewhere=1` adds which service each uses and whether it answers, and `work`: the texts, tasks and people done today and waiting, by instance |
| `GET /instances/:id/key` | manage, at the company | The Key tab's facts: the last four characters (key of 12 or more) and who added it (null if unlogged); tail shown is audited |
| `POST /instances` | manage | Sets one up from a definition, a label and every listed field; `201` |
| `POST /instances/:id/credential` | manage | The fields again; a secret left out keeps the stored one (a database error stops the save, never dropping it); a suggestion becomes confirmed |
| `POST /instances/:id/activate`, `/disable` | manage | This one sends, the old one is the first failover, or out (`out`); out of order |
| `POST /definitions/:id/test` | manage | Fields not yet kept, tried with the provider: the probe's answer; nothing stored |
| `POST /instances/:id/probe` | manage | Reaches the provider with the sealed key; keeps ok, when, how long, its words, the last 24; audited `providers.probe` |
| `POST /instances/:id/check` | manage | Quiet: once in 5 min, 4 s; audited on a flip |
| `POST /instances/:id/do` | manage | One [text, task or person](work.md) by hand, once per `key` (`KIT-E-1412` when the service did not do it) |
| `GET /instances/:id/work`, `DELETE …/work/:work` | read; manage | What it was lately asked to do, without numbers or addresses; take out one that waits for the key |
| `GET /checkup` | read | Every connection of every kind not suggested or off: last check, `sunset`, `deprecated`, `fixed`, `noKey`; a failing one's `mend` fields; never a key. `probe=1` reads nothing |
| `POST /detect` | manage | A domain's public DNS read for providers it uses; each new one a `suggested` instance with its evidence, audited `providers.detect` |
| `DELETE /instances/:id` | manage | Removes it and its credential; the active one is refused (`KIT-E-1405`) |
| `POST /keys/rewrap` | manage | After the KEK changed: every data key the portal keeps wrapped again, those of webhooks, automations, customer sign-ins and linked calendars too; `lost` counts those under a key it does not have |

Instances belong to a tenant (the Vendor is refused). An unlisted or empty field is `422`; a missing listed one
is `KIT-E-1403` naming it.

## Renewing a sign-in

`renewSignIn({ url, form, waitMs, fetch })` posts the refresh token to a service or the connect
relay and reads either: `tokens`, `nothing` (no answer), `refusal` (status
and OAuth `error` code) or `odd`. Email settings, the Website board, Google Calendar, Airtable and
Supabase use it, each saying its refusal its way; Gmail through the relay
(`createProviders({ relay })`).

## The adapters

`createEmailAdapter({ fetch?, connect?, now? })` gives one `send(opened, message)` and one
`probe(opened)` for every email definition, by transport: the email module never names a
provider.

| Part | What it does |
|---|---|
| HTTP templates | URL, headers and body rendered against `secret`, `config` and `message` (and `bulk`), signed; the message id by `messageIdPath` or `messageIdHeader`. An empty placeholder removes its key; a missing value in a URL or header is `KIT-E-1403`. In a form body a key ending `*` spreads an object |
| Headers | Every sending definition names the message's own headers (unsubscribe pair, `In-Reply-To`, `References`), at most 15; a test refuses one that forgets |
| Provider features | `tag`; `alwaysTracks: true` (Brevo, Sender); `bulk: true` uses the bulk way, refused while a `send.bulkNeeds` field is empty or the service has a `send.noBulk` reason (`KIT-E-1408`) |
| Attachments | 10 files, `https`. Fetched by Brevo, Resend, Sender, SMTP2GO; others get bytes from `read` (3 MB; Gmail and SMTP 1 MB); unread: nothing sent. Else `KIT-E-1408`. |
| Auth | `bearer`, `basic`, `api-key-header`, `none`, and `sigv4` (WebCrypto, checked against AWS's vector); `oauth2-client-credentials` refused by name (`KIT-E-1408`) |
| SMTP | TCP: 465 TLS, 587 STARTTLS before any credential, AUTH PLAIN or LOGIN, MIME written here; port 25 refused |
| The message | Checked once: well-formed addresses, no line break in a header, 50 recipients, no forbidden header (`From`, `Bcc`) |
| Refusals | `KIT-E-1407` with the status and a one-line answer, secrets blanked. `SEND_TIMEOUT_MS`, `BATCH_TIMEOUT_MS`. `failureOf(error)`: `network` (may have sent), `speed` (429), `allowance` (402 or a quota 429), `account` (401, 403), `message` (4xx), `provider` (5xx), `other` |
| Probes | Never throw: `{ ok, checkedAt, latencyMs, detail }`, with `sunset`, `deprecated`, `items` (the first four names of a `data` list). `probe.ready` fails an account that cannot send yet |
| Batches | A `batch` block (`path`, `max`, `idsPath`, `idPath`, `idempotencyHeader`) lets `sendBatch(opened, messages, key)` send `max` at once; `batchSize` is 1 without it. Resend: 100 a call |
| Usage | A `usage` block reads `day`, `month` and `plan` windows (`used`, `limit`, `left`, `resets`, a `when`); `usage(opened)` never throws. Read for Resend, Brevo, SendGrid, SES, SMTP2GO |
| Test inbox | `testInbox` (Resend's `delivered@resend.dev`): `@oltrem/email` sends one there while a domain is unproven, since each counts against the allowance |
| Domains | `createDomainClient({ fetch?, now? })`: `supports`, `create`, `read`, `verify`; refusals `KIT-E-1410`. `identities` (and `readIdentities`) lists each domain and address once |
