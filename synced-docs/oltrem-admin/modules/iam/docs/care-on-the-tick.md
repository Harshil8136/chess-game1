---
title: "@oltrem/iam: care on the tick, Needs you, the door, API keys"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/iam/src/care.ts, todo.ts, handover.ts, keys.ts, idempotency.ts, module.ts; packages/core-config/src/parts.ts]
---

# @oltrem/iam: care on the tick, Needs you, the door, API keys

> Part of [the @oltrem/iam README](../README.md).

## Care on the tick

Four rules kept without anyone remembering them (`src/care.ts`), each an extra of the Access part
on the Features page. Sign-in alerts start on; the other three start off.

| Kind | Id | What it does |
|---|---|---|
| Job, daily | `iam.expiring` | Emails each person whose own grant ends within 7 days (`EXPIRY_NOTICE_DAYS`), keyed `iam.expiring:<grant>:<end>` (once per end date). Group grants are not noticed. 200 a run; a refused message fails the run after the rest, and the next run sends what is missing. Its check sends nothing. |
| Health check, `access` | `iam.reviews` | Warns when an open access review is overdue, or none was opened for 90 days (`REVIEW_EVERY_DAYS`). |
| Email, at sign-in | `iam.sign-in-alerts` | A new or unusual sign-in emails the person after the answer: the browser (`deviceName`, also `@oltrem/iam/device`), the country, the time in the sign-in's zone and UTC (`localTime`), browser and country in the subject, and a link to one's sign-ins (`MY_SIGN_INS`) to **Report a sign-in** (`POST /me/sign-ins/report`: signs them out everywhere and tells whoever looks after access). Keyed `iam.sign-in:<person>:<device>`; the row is written even if none is sent. |
| Health check, `access`, hourly | `iam.unusual` | Over 7 days, warns on two countries within an hour, or 10 or more refusals for addresses with no account (`REFUSED_WARN`). Fails (an alert) when, in the last hour, a deactivated or blocked account tried again, or one network address was refused for `SPRAY_FAIL` (5) different accounts (not Access's server at the code step); warns on a wrong Google sign-in secret, which anyone can send. One query on the audit log's action index. |

**The Access sign-in copy** (`iam.access-log`, hourly, `src/access-log.ts`, every portal): with
`accessLogins` (core-http `accessLoginsFor`), logins Cloudflare Access kept for the portal's
address (24 hours on the free plan) with no `iam.sign-in` row from 1 minute before to 10 after
become `iam.access-sign-in` rows (`account` here, `idp`, `ip`, `country`, `ray`; refused unless active),
folded with `times`, at most `ACCESS_ROWS` (50) a run, the rest counted (`more`). Logins under 10
minutes old wait; cursor oltrem_meta `access_log_seen`. Without `access_log` it sleeps a day.

Without `mail`, nothing is sent. With `iam.expiring` and `iam.reviews` off, Home's Needs you tells
whoever looks after access instead. Cloudflare's bot score is not used.

**The main-inbox line.** Gmail files automatic notices under Updates; only the reader's filter or
contact keeps them in Primary. So the sign-in alert, the invitation and the alerts module's emails
end with `mainInbox(origin)` (`MAIN_INBOX`), pointing to `<portal>/notifications/told#primary`.

**Needs you** (`todo`, `src/todo.ts`, under `iam.self`): the requests and approvals the person may
decide, reviews with grants they may keep or remove, their own grants ending within 7 days; for
whoever may renew them (`standingAt`), others' grants ending within 7 days; for
`iam.bindings.manage`, "An access review is due" when none is open for 90 days and someone else
holds a grant; for `iam.keys.manage`, keys ending within 7 days or unused for 90
(`KEY_IDLE_DAYS`). `waitingFor` counts with the same rules the decisions check (never one's own
request), so nobody is sent to a decision the API would refuse.

## The door, and who gets in

Cloudflare Access stands on the Worker (`ACCESS_AUD` `worker`). `npm run deploy` sets it once with
Cloudflare's `cf` (`@oltrem/cli` `src/door.ts`); the Worker holds no key that could change it. The
door sends anyone a code by email (One-time PIN, a policy for everyone) and leaves the customers'
pages, webhooks, health check and styles open. Anyone may so take one of the 50 free Zero Trust
seats for a month, seeing nothing of the portal.

**A second step.** A policy before that one names who is also asked for an authenticator app, a
passkey or a security key, once a week a device: Owners (any kind of grant) and the Vendor always,
everyone when `iam.second_step` says so, others by their choice on the page You (`second-step.ts`).
The fleet writes it at each update and within a day of a change (`@oltrem/cli`
`src/door-second-step.ts`; both keep theirs in `oltrem_meta` `second_step`). Whoever it misses comes
in by the policy for everyone, so an old list locks nobody out. People add one in the account's App
Launcher, which the door opens to its own people first (`door-access.ts`); closed, nobody is asked.
Clients wait for a trial on the test portal (`STEP_TRIED`). **A lost phone:** the Vendor deletes the
old one in Zero Trust (Team & Resources, Users, MFA devices).

Who gets in is this module's list. A sign-in with no active account is refused with `KIT-E-2005`
("No account here"), except accepting an invitation (`POST /invitations/accept`,
`/invitations/mine`) and a person named at setup. People come and go on the Users page alone.

**The people named at setup.** Deploy step 2 writes `iam.setup_people` (`SETUP_PEOPLE_SETTING`,
lines `address owner|staff|team|vendor`; passed through `createIam({ settings })`). Each **gets in
at their first sign-in**: `handover.admitNamed` makes the account at the whole company, the Owner
as Owner, Staff as Member, Your team as Admin (each role made from its ready set when missing);
another Vendor gets a Vendor account. The grant is the Vendor's, reason "named at setup", audited
`iam.setup-admit`. Refused (`test/setup-admit.test.ts`):

- no company yet (the Vendor signs in first and makes it);
- an Owner after the handover (only an Owner adds one then);
- anyone after the handover unless the Vendor may enter at any time (`always`);
- an address with a waiting invitation is accepted as an invitation; a switched-off account stays
  off.

The Users page can invite them all in one press (`GET /setup-people` lists those without an account
or invitation); the Vendor is never asked for a second person (`templates/client/test/setup-people.test.ts`).

## API keys

Another system calls `/hooks/api/...` with a key (`src/keys.ts`; core-http's `keys`), made under
Integrations, API keys (`POST /keys`: name, role, location, optional end, 90 days on if left out, `null` none).

- **What a key is.** A service account (kind `service`, ends with its owner) given its role by the grant rules
  (`forKey`; else `KIT-E-2018`): never more than its maker may give, **never Owner**. `okey_` shows
  once; only its SHA-256 is kept (an HMAC, `h2:`, with `KEY_PEPPER`). No device, sign-in row or alert; last use at most hourly; 20 a
  company (`KEYS_MAX`).
- **Limits and controls** (migrations `0090`, `0105`, `0106`): calls a minute (1 to 120, `KEY_RANGES`; slower
  counts `weight` times), addresses (`KEY_ADDRESSES_MAX`), start, read only, a level a section
  (`id:view` reads, `id:edit` no DELETE, bare `id` all its role allows; `levelOf`; a new key starts at its role, levels under "Narrow what this key can do"), note, pause
  (one key, or `POST /keys/pause` for all the actor could give), a daily change cap (`KEY_DAY_CAPS`),
  taken by `changed` before a change runs, given back if it fails (core-http `keyChanged`), hours, `ai` (2: `aiPersonal`), `app` (`KEY_APPS`).
  `iam.ai_off` stops all AI; `strike` pauses a key (`KEY_STRIKES`, `KEY_PROGRAM_STRIKES`; Needs you), then climbs: `KEY_BLOCK_AFTER`
  more refusals since the pause is `iam.key-blocked`, a new country or `KEY_FLAG_NETWORKS` networks
  `iam.key-flagged` (`seen.shield`; flagged resumes only after leaked). With `edgeKeys`, each step,
  Resume and leaked put the zone's edge rule in step with the shielded keys (core-http `edge.ts`). `GET /keys/:id?proof=1`: the
  last `KEY_PROOF_HOURS` of refusals by code, place and call. Past `KEY_CALLS_A_DAY` calls a UTC
  day (per isolate, a door call once (`relayed`), saved to `guard.calls` every 50) a key pauses, `iam.key-day-paused`.
  `seen` (`0112`) learns its AI app (another pauses it, `iam.key-app-paused`), model and the
  AI door's tools it calls (`KEY_TOOLS`), and `seen.list`, the tool list it last loaded (`key-tools.ts`): `GET /keys/:id/tools`
  answers it beside today's, so the key's page says Up to date or Old list.
  Unknown, revoked or ended: 401; a call it may not make: 403 naming the permission its role
  lacks. Its page warns where levels or Send pass its role.
- **AI apps sign in** (`0107`, `src/app-sign-in.ts`): Allow makes a key of its own, secret never shown, or renews the app's last used one (`renew`): its settings stay, extra rights only when ticked, its old connection ends when the code is traded (at once when it was paused). Another account, ticked, adds `<App> 2` (`keyNameOf`); the
  app holds `oat_` (an hour) and `ort_` (once; a used one is kept until its year is over, about a row an hour of use, so an old one sent again ends the key's sign-ins, as does one sent again at once from another network or program), hashed; a used code is kept as long, so a second use ends what came of it; one Allow lasts a year (`APP_CHAIN_DAYS`) at most; unfinished after `KEY_SIGN_IN_GRACE_MS`,
  not counted in `KEYS_MAX`. Return addresses are each app's own (`callbackOf`); Gemini's web
  app only on Google's per-person relay form (`/r/` and `/a/` on the relay, its sandbox and test: six at once, so up to 8 return addresses); Le Chat, Grok and Perplexity by their one
  address each, its id also taken from a Basic header. Connect an AI app on the
  keys page (screens `AiConnect`, `?open=ai-connect`) gives each app's steps. Allow is a plain post (`data-reload`).
- **Powers** (`0109`, `src/key-powers.ts`): people and keys locked until `people` or `keys` is
  ticked (compile adds `KEY_POWER_CAPS`); a key gives only its own; `send` skips a yes.
- **Mail limits** (`0113`, `mail` JSON): recipients per email (`KEY_MAIL_PEOPLE`) and emails a day
  (`KEY_MAIL_SENDS`), on `KeyIdentity.mail` for a route's `mails`; `keys.mailed` counts one in a
  guarded `UPDATE`. An app's sign-in takes `APP_MAIL_PEOPLE` and `APP_MAIL_SENDS` (200, 5).
- A key stops with its owner: switched off for good, blocked for as long (`key-lookup.ts`).
- **Guards** (`0120`, `guard` JSON): `askFirst` refuses any change but an approved
  run; `noFiles` (core-http refuses a non-JSON answer); `rowsDay` (`KEY_ROWS_DAY`, counted by
  `keys.counted` after each answer, refused once reached; a sign-in takes `KEY_SIGN_IN_ROWS`);
  `daily`; `aiMoney` (money shown to AI apps, else left out by the CRM and hidden by field and in sentences, its files refused),
  `hideApi` (direct calls hidden too). A key
  tightens guards, never loosens them; gives at least its own `STRICT`. An AI app's change to `MCP_MONEY_CHANGES` needs a yes.
  Powers `delete` and `run` add no permission: the AI door reads them. `keys.care` (`iam.tidy`)
  pauses sign-ins idle `KEY_SIGN_IN_IDLE_DAYS` (`iam.key-idle-paused`), warns 14 days before an
  end, and emails `daily` keys' makers.
- **Key Shield**: keys end `_<crc32>` (`keyCheck`, refused before lookup). A new
  country (`KEY_PLACES`) is `iam.key-new-place`, or `iam.key-place-paused` with `placeLock`; a
  `decoy` call is `iam.key-decoy-used`; `/leaked` rolls, ends sign-ins, pauses. Alerts wake
  `iam.tidy` (`keys.alerts` emails once), as do `guard.warn80` (80 % of a cap), `guard.jump`
  (today over three times yesterday, `key-counts.ts`) and `guard.net` (a new network). `HOSTED_NETWORKS`: a hosted AI app's calls
  and token rows note `host`, or are Flagged `changed: 'network'` from another network.
- **Managing.** Rotate (`/roll`) shows a new secret once and keeps the old for `overlapHours`
  (`KEY_OVERLAPS`, 24 unless asked; `/stop-old` ends it now); a key making a key never gives more
  than it holds (`key-clamp.ts`). Change access grants the new role before ending the old; both and Change limits
  ask `governance.mayGive`. Revoke (`DELETE`) ends it; Delete (`/remove`) takes an ended key off
  the list. Revoke, rotate and delete end its AI sign-ins.
  `GET /keys/:id?activity=1` adds its last `KEY_HISTORY_ROWS` audit rows.
- **Rules.** `iam.keys.manage` (`floor: 'owner'`, `freshSignIn`). Every change is audited
  (`iam.key-made`, `-changed`, `-rolled`, `-paused`, `-resumed`, `-revoked`, `-deleted`);
  addresses are counted, never written. `@oltrem/core-health` counts its calls.

**Idempotency-Key** (`src/idempotency.ts`, `iam.idempotency`): first answers kept in
`iam_idempotency`, sealed under the KEK for their own row, a day (`hold:` ids a week), pruned with `iam_app_tokens` by the daily `iam.tidy`.
