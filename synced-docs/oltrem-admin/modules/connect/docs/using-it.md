---
title: "@oltrem/connect: using it, who may do what, a link, one-click sign-in"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/connect/src/module.ts, links.ts, oneclick.ts, types.ts]
---

# @oltrem/connect: using it, who may do what, a link, one-click sign-in

> Part of [the @oltrem/connect README](../README.md).

## Using it

```ts
const connect = createConnect<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  kek: (env) => env.KEK, // seals the one-click trip
  relay: async (env) => (await settingsFor(env)).get<string>(RELAY_SETTING.key),
  calendars, sheets, drives, papers, // what each part offers: `outgoing.ts` of the client template
  registry: providers.registry, // mounts website analytics
  off: partsOff,
});
```

A switched-off module's source offers and opens nothing. One-click uses the KEK and the setting
`connect.relay`; empty, the cards offer the pasted link only. Routes sit under `/api/connect`; apps read `/hooks/connect/calendar/<secret>.ics` and
`/hooks/connect/sheet/<secret>.csv`.

## Who may do what

| Capability | Lets them |
|---|---|
| `connect.self` (every account) | See, make (calendar) and delete their own links |
| `connect.share` (operate, bit plane 31) | Make a spreadsheet link; taken away, the person's sheet links open nothing |
| `connect.analytics.manage` (admin, company) | Connect, check, re-key and remove the website analytics apps |
| `connect.links.manage` (admin, company) | See everyone's links on `/connect/links` and delete any (audited `connect.end` with whose it was) |

A chat alert or automation needs `developer.manage`, checked by the Developer module.

## A link

A link reads as its person, with the access they hold when an app reads it. Its secret is 24
random bytes, shown once; the table keeps its SHA-256. One calendar link per
calendar app (`calendar:google-calendar`, `calendar:apple-calendar`, `calendar:outlook`, or
`calendar`); a new one replaces only that app's.

A link closes for good when its person deletes it, when an Owner signs out, blocks or switches off
the person (`iam_principals.signed_out_at` since it was made; a sign out everywhere is not one), or
after `idleDays` unread; it is deleted at the next try. During a block, or for a list the person
may no longer see, it opens nothing.

| `LIMITS` | Value |
|---|---|
| `sheets` | 20 spreadsheet links a person, counted in the statement that writes one |
| `pastDays`, `aheadDays` | The calendar holds 30 days back to 180 ahead, 200 items a source |
| `readEvery` | The last read written at most hourly |
| `idleDays` | 90 |
| `reads`, `readWindow` | 60 reads in 10 minutes in one isolate, then `KIT-E-0429` for the rest, before D1 is asked (each refusal logged) |
| `everyone` | 200 links on Everyone's links |

The invoices sheet holds the newest 500 at the person's places.

## One-click sign-in

Slack (`incoming-webhook`), Discord (`webhook.incoming`) and Google (`drive.file`, online, no refresh
token) in one press, the portal holding no app's secret. The Vendor runs one connect relay for every
portal (`packages/relay`); `ONE_CLICK` lists its services (also Supabase, Airtable, PostHog, Google
Analytics, Resend, Gmail, Google Contacts, Google Drive). Resend and Gmail start from Email
settings and come back there (`?signedin=<service>` or `?trip=<why>`), saved as the company's email
service (only its id answered). Google Contacts (`contacts.readonly`, an hour, no refresh) starts
with `then` (a `/crm` page), comes back `?contacts=<held>`, and `POST /google-contacts/people`
reads 100 a page (`page` = `next`) or `{expired: true}`; nothing is stored.

**Save to Google Drive** (relay `google-drive`: `drive.file`, 1 h) saves a file, invoice or
quote; `drives` of `createConnect` names the sources (read as the session, 20 MB max). A button
posts `what` (`files:<id>`) and `back` to `/connect/google-drive/save`; a sealed `__Host-gdrive`
cookie saves at once, else the trip first. It lands in a `<company> portal` folder, back
`?drive=saved`, `failed`, `signin`, `toolarge` or `busy` (20 an hour a person, counted in audited
`connect.drive-start` rows).

**A folder for each customer** (relay `google-drive-folders`: `drive.file`, kept) is the company's
connection `google-drive`, made with `providers.manage`. The job `connect.drive-folders` (hourly)
puts the PDF of each quote and invoice sent, and of each signed quote, in
`<company> customers / <customer>`: `PAPERS_A_RUN` (4) a run, the last 60 days first, each
version once (`providers_work`; the first days Drive itself is asked too). `papers` of
`createConnect` names the sources. It finds its folders by a mark, not a name, so a person may
rename or move them, and changes or deletes nothing. Paused, it saves nothing.

### Two-way Google Calendar

**Continue with Google** (relay `google-calendar`: `calendar.app.created`, `calendar.freebusy`)
needs `connect.self`. The portal makes `<company> portal` in the person's account; the job
`connect.google-calendar` (5 min, a person due each 15) puts, changes or removes up to
`SYNC.changes` (12) events a day back to 90 ahead, and remakes a deleted calendar.
`connect.google.busy` gives Bookings `KIT-E-3103` (Google silent 3 s never refuses). Disconnect or
another account removes and revokes; ended by Google: `calendar:google-sync:ended`.
`/google-calendar`: `GET`, `POST` (sync), `PUT` (choices), `DELETE`.
The card's choices, sealed with the tokens (`SyncSettings`, audited `connect.calendar-settings`):
sources left out, busy check, reminders (Google's, none, 10 or 60 min), Meet links (`off`,
`ticked`: bookings with `meet`, `all`: every entry with a `meet` field; never shifts).
An item with a `page` links back to it. `POST /google-calendar/events` and the automation step
`calendarStep` add an event of the person's own; `GET /google-calendar/free` answers free times.

| Safeguard | How |
|---|---|
| No secret in a portal | App ids and secrets are the relay's; it stores nothing, answers only GET |
| Only known portals | The relay returns only to an origin in `RELAY_PORTALS`, else no redirect |
| Only that trip | The answer is sealed (ECDH P-256, HKDF-SHA-256, AES-256-GCM) to the trip's own key, service and nonce with it; the private half stays in the browser under the KEK |
| Only from the relay | The relay's public key from `/key`; any other seal, or none, opens nothing |
| Only this person, now | Refused after `TRIP_MINUTES` (10), or for another person, company, nonce or service; every way back clears the cookie |
| Checked three times | The relay keeps only named fields with their prefix (`https://hooks.slack.com/services/`, `https://discord.com/api/webhooks/`); the portal checks again, then Developer |
| Same permissions | A chat needs `developer.manage`, a sheet `connect.share`; made as the person |
| No Google token in a portal | The portal sends the link's address sealed; the relay creates the sheet and returns only its address; the link is written only then |
| Never a dead end | One step only for an app the relay names at `/ready`; else the other way |
| Back to an automation | A Slack or Discord trip may carry `then`, a path under `/automations` only: the channel is saved for automations alone |
| Every trip said | `connect.oneclick-finish` in the audit log: `ok` with `account` (Google's verified email, Slack's workspace, PostHog's organizations), or `failed`/`refused` with the step that stopped it (`why`) |


### Supabase and Airtable, for the data part

`/data/connect/supabase` and `/data/connect/airtable` offer the sign-in to `data.manage` at the
company once the relay is set; starting it without that is refused before the trip. The answer is
never saved on the way back: it is held sealed under the KEK in a second 10-minute cookie
(`oltrem_connect_trip_held`, HttpOnly, Path=/connect), and the page asks "Connect <project>?".
Only **Connect** (`POST /api/connect/oneclick/held` with `use`) opens it, while the person still
holds `data.manage`, and saves it through `POST /api/data/connections` (fresh sign-in), so a way
back someone else hands over cannot connect their database.
Afterwards the cookie keeps only `made.<id>`, so Back or a second press opens that connection
("already connected", also on `KIT-E-4104`). **Cancel** clears it.

| Service | What the relay returns | Saved as |
|---|---|---|
| Supabase (Projects Read, Secrets Read) | Address, name and secret key (checked again: `<ref>.supabase.co`, `sb_secret_…`); several give a page of buttons, each signing in again with its ref sealed; none with a key says where to make one | The key, plus `access`, `refresh`, `expires` when all three read right (printable, at most 4,096 characters, at most a day) |
| Airtable (`data.records:read`, `schema.bases:read`, PKCE without a client secret) | The access token (an hour), the refresh token (60 days, replaced on use) and the integration's id; the page asks "Connect Airtable?" | `token`, `refresh`, `expires`, `client`; each portal renews itself |

The way back, confirm page and Cancel carry the service (`?p=airtable`). How the data part renews
is in its [timed checks page](../../data/docs/timed-check-and-home.md#sign-in-with-airtable).
