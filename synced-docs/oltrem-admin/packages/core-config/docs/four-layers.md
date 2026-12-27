---
title: "@oltrem/core-config: the four layers, the read path, the routes, the clock"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/core-config/src/config.ts, define.ts, module.ts, clock.ts]
---

# @oltrem/core-config: the four layers, the read path, the routes, the clock

> Part of [the @oltrem/core-config README](../README.md).

## The four layers

| Layer | Set by | Lives in | Changes |
|---|---|---|---|
| L0 kit defaults | The kit, in `defineSetting` | The code | With a kit release |
| L1 client file | The vendor at onboarding | The client repository, bundled | With a deploy |
| L2 system settings | The client's admins | D1 `oltrem_settings` (the truth), one KV snapshot, memory | Live |
| L3 secrets | The vendor or owner | Worker secrets, never in config | Without a deploy |

L2 overrides L1 overrides L0. A `client`-layer key is locked: a D1 value for it is ignored and
reported. A setting names which provider, never its key.

## The read path

```mermaid
flowchart LR
  R["request: config.ensure(ctx.waitUntil)"] --> M{"memory"}
  M -- "fresh" --> V["config.get(key): no I/O"]
  M -- "stale" --> V
  M -- "stale" -.->|after the response| KV["KV: one snapshot key"]
  M -- "cold" --> KV
  KV -- "missing" --> D1["D1: oltrem_settings (truth)"]
  D1 --> KV
  S["config.save(...)"] --> D1
  S --> KV
  S --> M
```

Reads stay in memory while the snapshot is fresh (`ttlMs`, a minute). A stale one is served and
refreshed after the response; a cold Worker asks KV and D1's version at once; a miss rebuilds from D1 and fills KV.
Each snapshot carries a short hash of the settings its Worker defines, their defaults and the
client file, so after a deploy that changes them the first read rebuilds from D1. A failed read
keeps the last good copy and reports one event; with none, `ensure` throws (R-10).
A save writes the row, its history row and the version bump in one transaction, rebuilds the
snapshot, writes KV once and updates the saving instance (a read from D1 that started before it
and ends after is dropped, never installed over it); `ensureVersion` lets a request carrying a
newer version catch up from D1. `seeSaves` (`saved.ts`) uses it: the answer to a save carries the
version in a ten-minute cookie, so the page after it is right from any copy of the Worker.

## Using it

```ts
import * as z from 'zod/mini';
import { createConfig, defineSetting, settings } from '@oltrem/core-config';

defineSetting({
  key: 'email.daily_limit',
  title: 'Daily email limit',
  description: 'Hard cap on emails sent per UTC day. 0 disables sending.',
  schema: z.number().check(z.int(), z.minimum(0), z.maximum(10_000)),
  default: 500,
  editableBy: 'owner',
});

const config = createConfig({ registry: settings, client: clientFile, db: env.DB, cache: env.CACHE });
// per request:
await config.ensure(ctx.waitUntil.bind(ctx));
const limit = config.get<number>('email.daily_limit');
```

A setting that is a key is `sealed: true`: kept sealed under the master key (`createConfig`'s `box`),
its history says only `sealed`, and `config.secret(key)` opens it. `config.reseal()`, in the hourly
check of the providers, seals one kept from before and follows a new master key.

A definition is refused at once when its key is not `module.name` (module id, name in lower snake
case), the key exists, its section is unknown or its unit is not a
short word. `settings.checkDefaults()` throws one error naming every default that fails its own
schema; the template's tests run it, not the Worker at load.

| Field | Does |
|---|---|
| `section` | One of `SETTING_SECTIONS` in this order: `company`, `email`, `money`, `people` (Users and access), `security`, `system` (Vendor only); left out, the module's (`sectionOf`) |
| `unit` | What a number counts (`days`, `MB`, `people`), shown beside its box |
| `setOn` | The page where a value the Settings page cannot draw is set (`/files?show=limits`) |

Settings meaning the same in several modules keep a key each (`invoices.currency`,
`quotes.currency`), shown together; empty follows the region.

## The settings routes

`createSettingsModule` is the `settings` module (bit plane 7); the Settings page reads and writes
through it.

| Route | Needs | What it does |
|---|---|---|
| `GET /api/settings/values` | `settings.read` | `{ items, standing, sections }`: each setting's title, description, section, live value and default (left out when sensitive), source (`default`, `client`, `system`), last change, control (`text`, `number`, `switch`, `choice`, `list`, `other` with `setOn`) and `canEdit`; `q=` finds by words |
| `PUT /api/settings/values/:key` | `settings.manage` at the company | `{ value, reason? }`: unknown `KIT-E-0404`, set in the client file or failing its schema `KIT-E-0422`, above the caller `KIT-E-0403`; else saved and audited `settings.update` with `changes` (a sensitive one only as changed) and the reason as `note`; from an AI app it waits in Approvals |
| `PUT .../look/:key` (`settings.theme`, `settings.nav_*`) | `look.default.edit`; colours `look.brand.edit`; a lock `look.lock` | the Appearance page's Publish: a lock row (`personal.*` false, `settings.nav_locked`) changes only with `look.lock` |
| `GET`, `PATCH /api/look/people/:id` | `look.person.edit` | another's colours |
| `POST .../brand/apply`, `GET .../brand/selections` | `look.brand.edit` or `brand.kit.manage` | a signed logo choice, audited, or the choices |
| `GET .../brand/cdn`, `POST .../brand/files`, `commit`, `github`, `rotate` | `brand.kit.manage`; keys `brand.key.manage` | the CDN tab; audited |

`editableBy` is read against the caller's `standing` from the session: the Vendor changes every
live setting, an Owner `owner` and `admin` ones, others with `settings.manage` the `admin` ones.

| Always registered | What it holds |
|---|---|
| `settings.look` (`LOOK_SETTING`) | The look an Owner set for everyone, `<palette>.<background>` (`emerald.dots`); empty leaves the client file's `brand.look` |
| `settings.portal_name` (`NAME_SETTING`) | The portal's name, 40 characters; empty, the client file's `name` |
| `settings.portal_mark` (`MARK_SETTING`) | The tile: empty for initials, `icon:<name>`, or `picture:<file>` under `ui/mark/` in the bucket |
| `settings.portal_tagline` (`TAGLINE_SETTING`) | The line under the name, 40 characters; empty, "Admin portal" |
| `settings.pinned` (`PINNED_SETTING`) | Up to 8 `Name \| /address` lines: stars for everyone, locked first in Starred; needs `menu.star.everyone`, audited `menu.changed` |
| `settings.menu` (`MENU_SETTING`) | The menu for everyone: order, hide, lock, roles; `PUT /api/settings/menu` needs `menu.arrange.everyone` (`menu.lock` for a lock) |
| `settings.nav_layout` (`NAV_LAYOUT_SETTING`) | `sidebar` (default), `compact`, `rail` or `focus`: how the menu is drawn for everyone who has not picked their own; the Owner may set it |
| `settings.nav_locked` (`NAV_LOCKED_SETTING`) | The Vendor's lock: everyone gets the portal's layout |
| `settings.palettes` | Vendor only: `{ allowed: 'all' or ids, default? }` |
| `settings.brand_cdn`, `settings.brand_key`, `settings.brand_key_next`, `settings.brand_changed` | The CDN's address (empty: off), its signing key and the next one while it rotates, never shown and kept sealed; when a logo last changed, so pages re-read it. A newly chosen logo wins over `settings.theme` colours and the icon |

The first five are Owner-editable, immediate, and read from memory with the parts on every request.

The region (`region.ts`), on Company, `admin`: `settings.currency` `CAD`, `.country` `CA`,
`.time_zone` `America/Toronto`, `.locale` `en-CA`. `regionOf`,
`currencyFor`, `timeZoneFor` read them.

## The company's clock

Moments are kept in UTC and shown on the company's zone. `wallClock(at, zone)` gives the day and
time there, `instant(day, time, zone)` the moment (a skipped time lands an hour later, a repeated
one takes the first), `nextDay`, `isTimeZone`; Intl holds the offsets. Each zone's formatter is made
once per isolate, since the first also loads the zone data (10 to 30 ms); `warmClock()` runs in the
Worker's global scope, outside the first request's CPU.
