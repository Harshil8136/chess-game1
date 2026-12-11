---
title: "The fleet: every push to the kit updates every client's portal"
status: living
owner: vendor
last_verified: 2026-12-05
sources: [packages/cli/src/fleet.ts; packages/cli/src/fleet-install.ts; packages/cli/src/choices.ts; packages/cli/src/release.ts; Cloudflare Workers Builds documentation, read 2026-11-11; the owner's choices of 2026-11-11, 2026-12-04 and 2026-12-05; Workers Builds limits, read 2026-12-05]
---

# The fleet

> **In plain words.** Every push to the kit's `main` updates the Vendor's test portal, and each
> client's portal at most once a day, by itself. Cloudflare's builder runs once, in the Vendor's own
> account: the test portal first, then, when it is healthy, each client due for its day's update,
> from the choices it made at its first deploy. Each update
> saves a restore point, applies migrations, deploys, checks the portal answers, and steps back when
> it does not. A portal that did not update gets a GitHub issue, closed by a later good run.

No client repository and no GitHub Actions minutes are needed. The kit is connected once, to the
Vendor's account, and reaches the clients' accounts with a key. It uses the Vendor's free build minutes (3,000 a month, one build at a
time, 20 minutes each); a portal takes one to two minutes, and an unchanged one is skipped.

## What one run does

0. **Order** (2026-12-05): test portals, clients oldest first, then up to 2 new portals (none while
   a test portal fails). Nothing starts after 12 min; a throw stops one portal only.
1. **Finds the portals**: in every account the key opens, a database `<worker>-db` whose Worker has
   `CLIENT_ID` `<worker>`. Anything else is left alone.
2. **Reads each portal's choices**: the `build_choices` row of its `oltrem_meta`, written by every
   `npm run deploy`; for an older portal, its running Worker's `PUBLIC_HOST` and whether it has
   Mail's sending binding (its name from the Worker's until a deploy records the real one).
3. **Test portals first**: the Workers in `OLTREM_FLEET_FIRST`. If one fails or is not found, no
   client is touched.
4. **Once a day for clients** (2026-12-05, the owner's pick): a client released less than 20 hours
   ago says `waiting` and when it is due (`fleet_released_at`); the next run brings it the day's
   pushes. Test portals get every push; `[release now]` in the commit's message releases every client.
5. **Moves a master key nobody holds**: a portal on the `KEK` Worker secret gets a new stored key and
   is released to bind it; the old secret goes once no data key names it (`fleetKek`).
6. **Skips what is current**: a fingerprint of `packages`, `modules`, `vendor`, `templates/client`
   and the choices is kept after a good update; a docs-only push updates nobody.
7. **Updates the rest**: copies the client template to `.fleet/`, writes the choices (with its
   Parts page's add-ons), and runs
   `oltrem release` (restore point, migrations, deploy, health check, step back). The database is
   never stepped back: kit migrations only add (`scripts/migrations.test.mjs`). On a portal's own
   address it then makes sure the zone has the rate-limit rule `oltrem_hooks` (30 calls to `/hooks/`
   in 10 s from one address at one location, refused 10 s at the edge); a zone with a rule of the
   client's own is left as it is (the free plan allows one), and a key without Zone WAF Edit is
   named with the fix. Then the edge block (2026-12-06): the portal's own key ("Oltrem portal
   <worker>") gets Zone WAF Edit on that zone, and oltrem_meta `edge` says which zone, so the
   portal keeps one custom rule `oltrem_keys` refusing its Blocked and Flagged keys before the
   Worker runs; a key named plain "Oltrem portal" is taken too, any other is named with the fix.
   Then the sign-in copy (2026-12-10): the same key gets Access: Audit Logs Read on its account,
   and oltrem_meta `access_log` names the account and the portal's address (its workers.dev one
   without its own), so the portal's hourly `iam.access-sign-in` rows hold Access's logins.
8. **Links the sign-in service**: finds `oltrem-relay` (workers.dev on) in the accounts the key
   reaches; each portal with its own address and an empty "Sign-in service" setting gets the relay's
   address (history `oltrem fleet`, cached settings cleared); a set value is never replaced. The
   relay's `RELAY_PORTALS` is rewritten only when the portal list changes (`relay_mark`); each relay
   login's team adds `note:<team>:<host>` (its workers.dev address if it has no other), where the
   relay sends its notes (none for a team two portals share). No relay
   is only said; a relay in two accounts links nothing and turns the build red.
9. **Links the brand CDN** alike: `oltrem-brand`'s domain fills each empty `settings.brand_cdn`.
10. **Says how it went**: the accounts reached and any portal-like database passed over, then a line
   per portal (`updated`, `unchanged`, `off`, `held`, `failed`) with its steps, and wrangler's error
   lines on a failed deploy. Red when any portal failed or was held, a door or Vendor could not be
   set, or none was found. A failed update is a `failure` row in the portal's Deployments. With the
   GitHub token, an issue `Fleet: <worker> did not update` per portal (a comment when open), closed
   by the first run that updates it.

**Kept out**: `autoUpdate` false in `build_choices` (a later `npm run deploy` keeps it); set it true
to return. A repository with its own modules (`ownModules`) is kept out too: the fleet does not
build them, so it stays on `npm run deploy`.

## A new client

The client adds the Vendor as Super Administrator and a card; the key reaches it when its Account
Resources are All accounts. The next run (any push, or Retry)
gives every account with no portal and no other Worker a portal named after the account (Info@acme's
account is Acme, `acme-portal`; a name another portal has gets a number, `acme-2-portal`), signed in
to first by the Vendor of the portals already there. An account that runs other Workers is only
said. `OLTREM_FLEET_NEW` overrides, one line each: `account id | client name | Vendor email`, or
`account id | skip`. R2 must be on, and a Zero Trust organization is made when missing. Then it installs as `npm run deploy` would: workers.dev address, master key in
Secrets Store, the portal's own key (D1 Write, Account Analytics Read), database, deploy and health
check, the Vendor's email, alerts, the backup's settings and the Access door. A stopped run carries on. Each release keeps the door (email code, Cloudflare, Google and GitHub through the sign-in service); the relay is told each team (`oidc:`).

- **The client's account needs a card on file**: R2 stays off without one, even on the free plan;
  the run says so and installs nothing until it is on.
- **The backup key is the Vendor's**: after the first sign-in, Backups, Download the backup key.
  The portal keeps only the public half; the file is the only way to open a copy, so no private key
  passes through a build.
- **One Builds connection only**: the kit is never connected to Workers Builds inside a client's
  account (its default deploy fails with `wrangler: not found`); the fleet reaches it from here.

## The one-time setup

Nothing is written in a repository; the key lives only in Cloudflare's build secrets.

1. **Be a member of every client's account**: Manage Account, Members, Administrator. An account the
   Vendor cannot open stays on `npm run deploy` by hand.
2. **Have a test portal**: `npm run deploy` from `templates/client` in the Vendor's own account.
3. **Make the fleet key** under My Profile, API Tokens, Custom token (not an account's own API Tokens
   page, which reaches one account only):
   - Account: Workers Scripts Edit, D1 Edit, Workers KV Storage Edit, Workers R2 Storage Edit,
     Queues Edit, Account Secrets Store Edit, Account Settings Read. Secrets Store Edit binds and
     moves a portal's master key; without it such a portal's release is refused by wrangler. An existing key gets it by Edit on the token: its value stays.
   - Account, for new clients (2026-12-04): Account API Tokens Edit (the portal's own key, its edge right),
     Access: Apps and Policies Edit and Access: Organizations, Identity Providers, and Groups Edit
     (the door).
   - Zone: Workers Routes Edit, Zone WAF Edit.
   - User: Memberships Read, User Details Read.
   - Account Resources: the accounts with portals, or All (the fleet acts only on portals and
     `oltrem-relay`). Zone Resources: All zones. TTL: at least a year.
4. **Connect the kit once**: Workers and Pages, Create, Import a repository, the kit, project
   `oltrem-fleet`:
   - Branch `main`, root `/`; build `npm run build`; deploy `npm run oltrem -- fleet`;
     watch paths `packages/*`, `modules/*`, `vendor/*`, `templates/*`.
   - `OLTREM_FLEET_TOKEN` (secret, the key); `OLTREM_FLEET_FIRST` (the test portal's Worker, commas
     for several); optional `OLTREM_FLEET_GITHUB_TOKEN` (fine-grained, Issues read and write on the
     kit only), `OLTREM_FLEET_REPO` (`owner/name`) and `OLTREM_FLEET_VENDOR` (secret, the Vendor's
     email, set on every portal, else copied from one; more addresses after commas are named there as
     Vendors); `OLTREM_FLEET_HOOK` (secret, this build's deploy hook, for Start the fleet every day).
5. **Try it**: Deployments, Retry; the log lists every portal. `npm run oltrem -- fleet --check` with
   the key set says the same, changing nothing.

**The key** can deploy Workers, change their databases, storage and queues, a zone's rate-limit
rule, Access apps and account-owned keys, and nothing else (not members, billing or DNS). Rotate it yearly, or at once if seen:
a new key with the same permissions, replace the secret, delete the old one. Its row is in the
[token registry](tokens.md).

Tests: `packages/cli/test/fleet.test.ts`, `fleet-install.test.ts`.
