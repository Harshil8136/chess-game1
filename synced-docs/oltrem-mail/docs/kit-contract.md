---
title: "The agreement between Oltrem Mail and the kit"
status: living
owner: vendor
last_verified: 2026-12-12
sources: [modules/email/src; modules/campaigns/src; modules/mail/src; kit/kit.json; oltrem-admin vendor/mail/README.md and docs/architecture.md]
---

# The agreement between Oltrem Mail and the kit

> **In plain words.** Oltrem Mail runs inside the portal the kit builds and uses the kit's
> sign-in, permissions, audit trail, settings and look. This page says
> what mail takes from the kit, what it gives back, each side's numbers, and how a
> change crosses from one repository to the other.

## What mail takes from the kit

Mail never builds its own of these.

| Need | From the kit | The rule |
|---|---|---|
| Sign-in and sessions | `@oltrem/iam` | every page and `/api/*` route goes through the kit's pipeline: identity, then the CSRF check on a change; only `/hooks/<module>/` is public, mounted before identity |
| Permissions | `@oltrem/iam` | each module declares its capabilities on its own bit plane, checked by the kit's check; the Owner and Vendor floors, roles, grants and fresh sign-in are the kit's |
| Audit trail and logs | `@oltrem/core-audit`, the kit's alerts | every change is audited through the kit's wrapper; mail keeps no log store of its own |
| Settings | `@oltrem/core-config` | settings are rows in the client's database, never new variables (R-09) |
| Sending and jobs | `@oltrem/core-outbox`, `@oltrem/core-module` | a message leaves through the outbox, with the kit's lease per message key; scheduled work is a job the kit's tick runs. A job that polls declares `idle` and answers `'idle'` when it found nothing (a slower pace), and the write that gives it work calls `wakeJobs`; `Outbox.prune` removes finished sends, which `email.outbox` calls; the tests take `@oltrem/core-jobs` for the jobs' table |
| Providers | `@oltrem/providers` | provider instances, their sealed keys, adapters and failover order; the email module hands its registry to the Mail add-on (`Email.providers`), which keeps an ImprovMX key there as kind `forwarding` |
| Errors | `@oltrem/core-errors` | codes in the blocks mail holds (below) |
| The look | `@oltrem/core-ui`, `@oltrem/core-module/pages` | the kit's tokens and primitives, pages under the sidebar's one Email entry (the folder pane is the only menu: Inbox and the boxes, Sent, Drafts and scheduled, Campaigns, Deliverability, Email settings), phone first (R-12); what a press did (done, refused, imported, sent with Undo) in the kit's `Toasts`, a state of things in the page; the kit's stylesheet is built from mail's packed pages; Email's pages are drawn in the kit's `MailShell`, and the kit's sending log (at `/email/log`; `/email` is the inbox or Sent) joins them through the screens' `frames` option, which the client fills with `emailFrame` from `@oltrem/email/pages`; the kit sends `/settings/section/email` and `/settings/section/campaigns` to `/email/settings` and `#campaigns`; a row's command marked `data-optimistic` changes the row before the portal answers, through the kit's frame script |
| Storage | the client's one database and one bucket | no second Worker, database or bucket; never KV for mail (M-3) |

## What mail gives the kit

Three packages. `@oltrem/email` and `@oltrem/campaigns` keep their old names, and every client has
them: pages, routes under `/api/email` and `/api/campaigns`, public hooks
(`/hooks/email/<instance>/<token>` for delivery reports, `/hooks/campaigns/u/<token>` for
unsubscribe) and migrations. `@oltrem/mail` is the add-on a client gets only when Mail is ticked.
Each module's README owns the lists of its capabilities, settings, errors and routes.

### How a client wires the add-on

The kit's tool writes one file into a client that ticked Mail:

```ts
// src/mail.ts, written by the kit's tool when Mail is ticked
export { createMail as mail } from '@oltrem/mail';
```

The client builds email first, then the add-on from it, and hands the add-on's route back to
email, which reads it on each message (so the order of building does not matter):

```ts
let addon: MailAddon<Env> | undefined;
const email = createEmail<Env>({ /* as today */ route: () => addon?.route, alerts /* optional: the kit's alerts */, writesLeft /* optional: D1 rows left today, for a CSV import; `createMail` takes it too, against a flood */ });
addon = mail?.({ email, /* the rest of MailAddonDeps, below */ });
// modules: [..., email.module, ...(addon ? [withPages(addon.module, mailPages)] : [])]
```

| Dependency | What the client hands in |
|---|---|
| `bindings` | `db`, email's database; `core`, the main one when they differ: the providers, the audit log and people are read there |
| `on` | whether the `mail` part is on (ticked at setup and not switched off) |
| `settings` | the portal's settings, read live; mail reads `mail.cloudflare_first` |
| `binding` | `env.EMAIL`, the `send_email` binding the deploy adds with Mail |
| `token` | the portal's own Cloudflare key (`KIT_OPS_TOKEN`) |
| `account` | the client's Cloudflare account, from the setting the deploy writes |
| `plan` | the client's Workers plan, from `health.cloudflare_plan` |
| `index`, `report` | the capability index and the error reporter, as for every module |
| `bucket` | the client's one bucket (`FILES`); the inbox keeps each message whole under `mail/inbox/`; without it the inbox refuses mail and its health check fails. `@oltrem/email` takes the same bucket in `bindings` for files attached on Write, under `mail/attachments/`; without it Write offers no files. `@oltrem/campaigns` takes it there too, for old campaigns' people (`archive/campaigns_recipients/`); without it they stay in the database |
| `worker` | the Worker's own name, as the client's wrangler file names it; each mailbox's routing rule sends its mail to it |
| `notify`, `presence` | optional, team inbox: `notify(env, tenantId, principalId, { title, href })` tells a person a note mentioned them, a conversation is theirs or a reply is late; `presence(env)` is the namespace of the `MailPresence` Durable Object (`MAIL_PRESENCE`, SQLite-backed, class exported by the Worker entry), else no "is replying" |
| `tasks` | optional: `may(env, session, scopeId)` and `add(env, actor, task, origin)`, the kit's Tasks module (its rights and audit), for a task made of a conversation |
| `automations` | optional: `(env)`, whether they are on, for a rule |
| `replied` | optional: `(env, reply)`, told of each reply (`MailReply`) |
| `look` | `@oltrem/email`, optional: `(env)`, the company's name, logo (`logoBack`: its background), colours, contacts and `country` (`EmailLook`); without it notices stay plain |
| `local` | optional: true only on the builder's computer (the kit hands `(env) => !env.ACCESS_AUD`, so a deployed portal is never local); a mailbox is then made without Email Routing, so mail tried there reaches the inbox; forwarding asks Cloudflare nothing (everyone an alias names counts as confirmed); and Send a test is offered on Forwarding and Mailboxes |

The client's Worker hands every arriving message to the add-on, and refuses mail when there is
none:

```ts
email: (message, env, ctx) =>
  addon ? addon.receive(message, env, ctx) : message.setReject('Unknown recipient'),
```

On the builder's computer **Send a test** (`POST /api/mail/try`) hands the add-on a message as
Email Routing would; `oltrem mail try` posts one to `/cdn-cgi/local/email`, the same handler.

`MailAddonDeps` and `MailAddon` are exported by `@oltrem/email` (`src/addon.ts`), so the client
types the wiring without importing the add-on. Two optional deps serve people's mailboxes:
`people(env)` answers every person of the portal, inactive ones too (`PortalPerson`: id,
tenantId, name, email, active), and `alerts` is the same `EmailAlerts` object email takes. A
person with no mailbox right is stopped by the kit's route check; owners go through. With Mail on, the deploy adds the `send_email`
binding `EMAIL` and the key's three extra rights: Zone, DNS, Edit; Email Routing Rules, Edit; and
Email Routing Addresses, Edit. Onboarding a domain for Email Sending has no API, so the setup
page gives that one step as a tap in the Cloudflare dashboard (setup.md section 2). Email
Routing Rules, Edit is also what makes each mailbox's rule; without it a mailbox says the
dashboard step and the `mail.soon` job tries again.

The inbox gives the kit three things to show: a Home figure (unread conversations), a search
section (mail by its words) and a privacy search (messages from an address). Its health check
and its hourly job are both `mail.inbox`; a second job, `mail.soon`, runs every five minutes while
any of this is on a short clock, hourly otherwise (snoozed conversations whose time came, addresses
waiting for their verify link, rules not made yet, and forwarding's waiting addresses, rules and one
domain a run). Forwarding (bundle F) adds the health check `mail.forwarding`, the page
`/email/settings/forwarding` (the old `/email/forwarding` answers 301) and nothing the kit wires:
aliases to several people reach the same `email` handler, and `receive` hands them on before the
inbox. The Home figure counts the inbox's unread conversations, not Updates or Snoozed. The
Allowance page may read `GET /api/mail/inbox/usage` for the inbox's share of the database and the
bucket.

The reader script is served by the public hook `GET /hooks/mail/reader/<version>/<file>`. Its
answer is kept for ever (`public, max-age=31536000, immutable`), since its address changes with any
byte of it; the kit's HTTP layer sets `no-store` on any other hook's answer.

The route taker the add-on hands back also writes a sending domain's missing records on
Cloudflare (`records`, optional on `RouteTaker`), which email's provider card calls in the same
press, with no change to the wiring. The card's page (Email, Set up) also writes the settings
`email.from_address` and `email.from_name` through the kit's settings API
(`PUT /api/settings/values/:key`) as the signed-in person, so it needs the kit's settings routes
(every client has them). Mailjet's definition in the kit has no DNS fingerprint, so its generic key
is placed by one tap; an `spfIncludes: ['spf.mailjet.com']` fingerprint would place it by DNS.

## Numbers each side holds

| Kind | Mail holds | A new one |
|---|---|---|
| Migrations | `0011`, `0020`, `0043` to `0050`, `0052` to `0054`, in the kit's one series; mail's, email's and campaigns' from `1000` up to `1043` (each one's table lists what it makes: [mail](../modules/mail/docs/pages.md), [email](../modules/email/docs/tables-and-the-error-codes.md), [campaigns](../modules/campaigns/docs/routes.md)), `1023` to `1025` being the baselines (2026-12-11) | mail's new migrations number from `1000` up; the kit keeps its own series below; a client's own start at `5000` |
| Permission bit planes | `3` email, `13` campaigns, `30` mail | the kit's thread reserves the next free plane in the kit's architecture table first |
| Error codes | the `1500`s email, the `2500`s campaigns, the `4000`s mail (`4001` to `4009` used) | the kit's thread reserves a block the same way |

## How a change crosses

```mermaid
flowchart LR
  subgraph kit[oltrem-admin thread]
    KP[pnpm kit:pack]
    VM[vendor/mail/ refreshed<br/>pnpm install, pnpm ui:build, verify]
  end
  subgraph mail[Oltrem Mail thread]
    KR[pnpm kit:refresh, verify]
    MP[commit, verify, pnpm mail:pack]
  end
  KP --> KR
  MP --> VM
```

- **A kit change mail uses:** the kit's thread packs the kit and tells the mail thread, which
  refreshes `kit/`, runs `pnpm verify` and fixes what broke before its next push.
- **A mail change:** the mail thread commits, runs `pnpm verify` and `pnpm mail:pack`, and tells the
  kit's thread, which copies the folder into `vendor/mail/`, runs `pnpm install` (and `pnpm
  ui:build` when a page changed), runs its verify and pushes. The folder includes `published/`,
  every document of this repository at its own path; the kit's docs mirror rebuilds
  `synced-docs/oltrem-mail/` from it on that push, so mail's documents are public with every pack
  and never need a step of their own.
- **A change to this agreement** (a new capability plane, error block or migration range, a
  hook address, a kit interface mail needs, a permission floor, a step in the setup page, the
  shape of what is audited or logged): the thread that wants it messages the other thread first.
  Neither pushes it alone. The owner's approvals stay in the thread doing the work.
