---
title: "@oltrem/users: using it, the switch, sign-ins, notifications, the routes"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/users/src/module.ts, people.ts, notifications.ts, notice-state.ts]
---

# @oltrem/users: using it, the switch, sign-ins, notifications, the routes

> Part of [the @oltrem/users README](../README.md).

## Using it

```ts
import { createApp } from '@oltrem/core-http';
import { createIam } from '@oltrem/iam';
import { createUsers } from '@oltrem/users';

const bindings = (env: Env) => ({ kv: env.CACHE, db: env.DB });
const iam = createIam<Env>({ bindings, audience: (env) => env.ACCESS_AUD });
const users = createUsers<Env>({ bindings, sessions: iam.sessions });
const app = createApp<Env>({
  modules: [iam.module, users.module],
  startup: iam.startup,
  session: iam.sessions.hook,
  authorize: iam.sessions.authorize,
});
```

`users.self` is held by every account.

## Capabilities

Bit plane `1`, both in every Owner role: `users.read` (the directory) and `users.manage`
(switching, blocking, sessions, others' profiles).

## The directory and the profile

A profile is a display name (`DISPLAY_NAME_MAX`, 80), a locale (`es`, `pt-BR`, or empty for the
portal's) and a look (`LOOK`, or empty for the portal's); one's own, or
another's with `users.manage`. The directory lists every person and
service account but the Vendor, searchable by address or name (`%` and `_` as typed), filtered by
kind and state, paged; grants are IAM's (`GET /api/iam/people/:id`). A row carries
`lastSignedInAt` (the last sign-in on a new browser) and `blockedUntil`.

## The switch, blocks and sessions

Every rule, in order: never yourself (`KIT-E-2008`); never an Owner (`KIT-E-2102`); only a person
whose every allow grant, own or a group's, is below your standing there (`KIT-E-2007`); one
already so is nothing to change (`KIT-E-2101`). The Vendor
stands above everyone but an Owner. A reason is kept when given.

| Action | What it does | Audited |
|---|---|---|
| Deactivate, reactivate | Off ends its sessions (`KIT-E-2005` next request) and the API keys they look after (`apiKeys`, said first); keeps the rest | `users.deactivate`, `users.reactivate` |
| Block | With `until` (up to `BLOCK_MAX_DAYS`, 366) writes `iam_principals.blocked_until` and ends every session (the door says `KIT-E-2017` and the time); without a time, switches the account off; meanwhile no notice is emailed to them | `users.block` |
| Unblock | Lifts either kind (`KIT-E-2101` when none); ended sign-ins stay ended | `users.unblock` |
| Sessions | See another's remembered sign-ins (`moved`: where else it was used), end one, or all ("Sign out everywhere"); never your own here; an Owner or the Vendor ends anyone's | `users.session-end`, `users.sign-out` |
| A session's end time | `endsAt` up to `SESSION_END_MAX_DAYS` (30), `null` clears | `users.session-change` |
| Profile | Another's name or locale | `users.profile` |
| Look | Another's theme (`look.person.edit`, below you); everyone's put aside (`look.brand.edit`) | `users.look`, `users.looks-aside`, `-back` |

Ending every session is written and moves the policy version before stored sessions go, so one that
outlives it is refused within one recheck; a failed removal goes to `report`.

## Sign-ins and downloads

For `users.manage` at the company:

| Route | What it answers |
|---|---|
| `GET /signed-in` | The last 24 hours' sign-ins by person, from the audit log (`SIGNED_IN_ROWS` 500, `REFUSED_ROWS` 50): browser, country, `new` or `unusual`, `endedAt`, then the refused ones (`refusedDays` 1 to 14). Each person has `seen` (half hours, from IAM), each sign-in its `answer`, each refusal the near miss `like`. A browser open since yesterday is not listed; `probe=1`: only whether the caller may |
| `POST /sign-out-everyone` | An Owner or the Vendor (else `KIT-E-2104`): `signed_out_at` on every other active person, one policy move: refused within five minutes, not the Vendor or service accounts; audited |
| `GET /sign-ins` | The audit log's sign-ins (90 days), `SIGN_INS_PAGE` (50) a page by `before`; `outcome`, `q` |
| `GET /export`, `GET /sign-ins/export?days=` | CSV of the users, and 1 to `EXPORT_DAYS` (90, default 30) days of sign-ins, `EXPORT_ROWS` (5,000) each, by `csvCell`; audited `users.export`, `users.export-sign-ins` |

## Notifications

What a module tells a person, or the Vendor, lands here, by email, or both (`NOTIFY_CHANNELS`:
`both`, the default, `portal`, `email`, `off`). `notifications.deliver(db, notice)`: one read, one
batch, answering the addresses to email. A row keeps the subject, `NOTIFICATION_TEXT_MAX` (2,000)
characters and the text's last portal path, else the module's first page; one key per person.
`createUsers({ notifies })` names the modules to choose for (`always`: never off).
With `zone` and `createUsers({ mail })`, an email may wait (`heldUntil`): quiet hours, or 8 a.m. if
daily, never the Vendor's, `always` or `now`; `users.morning-emails` sends what is unread, as one.
An item's `kind` is its key's first part. `createUsers({ states })` gives a kind the `sql` of its
state and facts (what the reader may see now, by `places`) and of what is `waiting`: first,
up to `WAITING_MAX` (50). With `ask` whoever may answer sees it untold (`notice-untold.ts`);
its row is written once they open, mark or answer it. Put off: `later`.
Pages of `NOTIFICATIONS_PAGE` (30); the bell counts to 100;
`users.notifications-prune` drops them past `NOTIFICATION_DAYS` (90). Not audited.

## Personal data and search

A privacy request gets the account (address, name, language, on or off, made), every role with
place, effect and days, and each notification's module, subject, day and if read. The portal's
search (a module part, `users.read`) finds people by address or name.

## The routes

| Under `/api/users` | Needs | What they do |
|---|---|---|
| `GET /people`, `GET /people/:id` | `users.read` | The directory (`q`, `kind`, `active`, `state`, `role`, `counts`), one person |
| `POST /people/:id/deactivate`, `/reactivate`, `/block`, `/unblock`, `/sign-out` | `users.manage` | As above; `sign-out` answers `{ ended }`; `POST /people/many` blocks or signs out up to 50, an answer each |
| `GET /people/:id/sessions`, `DELETE` and `PATCH /people/:id/sessions/:device` | `users.manage` | Sessions (at one location: of those below you), end one, set its end |
| `PATCH /people/:id/profile` | `users.manage` | Another's profile |
| `GET /signed-in`, `POST /sign-out-everyone`, `GET /sign-ins` | `users.manage` at the company | As above |
| `POST /people/:id/sign-ins/:device/ask`, `/fine` | `users.manage` at the company | Asks "Was this you?" (Notifications, email); marks it fine |
| `POST /me/sign-ins/:device/mine` | `users.self` | The person's yes; one from that same browser is said as such |
| `GET /export`, `GET /sign-ins/export` (`probe=1` asks only) | `users.export` at the company | The downloads; joins manage |
| `GET`, `PATCH /me/profile` | `users.self` | My own |
| `GET /me/frame` | `users.self` | The frame's read: `{ unread, look, prefs }`; `unread` is kept a minute in memory; `?fresh=true` reads it again |
| `POST /me/prefs` | `users.self` | My choices (`oltrem.prefs/1`): one write, `v` up, session copy and `__Host-oltrem_prefs` cookie set; a beacon sends it 2 s after a press |
| `GET /me/views?path=`, `POST /me/views`, `DELETE /me/views/:id` | `users.self` | My saved views of a page; the same name replaces |
| `GET /me/notifications?before=&unread=&module=&also=`, `GET /me/notifications/unread` | `users.self` | `waiting`, `items`, my `modules`, unread; the bell |
| `POST /me/notifications/:id/read`, `POST /me/notifications/read` | `users.self` | One read, new (`read: false`) or put off (`later`, a week at most); all (or a `module`) but `questions` |
| `GET`, `PUT /me/notifications/choices` | `users.self` | How each module tells me; else 422 |
| `GET`, `PUT /me/notifications/times` | `users.self` | When my emails wait: `quiet`, `daily`, `zone` |

Module parts: the team on Home and Get started's "Invite your team"
(done once a second person is active or an in-date invitation waits; the handover's invitation does
not count).
