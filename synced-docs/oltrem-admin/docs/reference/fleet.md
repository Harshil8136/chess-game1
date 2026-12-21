---
title: "The fleet: every 6 hours the kit's changes reach every client's portal"
status: living
owner: vendor
last_verified: 2026-12-21
sources: [packages/cli/src/fleet.ts; packages/cli/src/fleet-install.ts; packages/cli/src/choices.ts; packages/cli/src/release.ts; Cloudflare Workers Builds documentation, read 2026-11-11; the owner's choices of 2026-11-11, 2026-12-04, 2026-12-05 and 2026-12-21; Workers Builds limits, read 2026-12-05; build watch paths and deploy hooks, read 2026-12-21; modules/github/src/github.ts]
---

# The fleet

> **In plain words.** Every 6 hours the Vendor's test portal starts one build in the Vendor's own
> account: the test portal first, then, when it is healthy, each client due (at most once a day),
> from the choices it made at its first deploy. Release now on the test portal's Deployments page
> releases every portal at once. A run with nothing new updates nobody. Each update saves a restore
> point, applies migrations, deploys, checks the portal answers, and steps back when it does not.

No client repository and no GitHub Actions minutes are needed: the kit is connected once, to the
Vendor's account, and reaches the clients' accounts with the keys. It uses the Vendor's free build
minutes (3,000 a month, 20 minutes a build); a portal takes one to two.

## When it runs (2026-12-21)

A push builds nothing (step 4's watch path), to save build minutes:

- **Every 6 hours** the test portal's job `github.release` calls the deploy hook
  (`OLTREM_FLEET_HOOK`, kept in its `fleet_hook` by every run). A run
  with nothing new updates nobody.
- **Release now** (the test portal's Deployments page, `github.release.run`, the Vendor only)
  marks `fleet_release_asked` and calls the hook; that run releases every client in waves and
  clears the mark. `[release now]` in commits is gone.
- The Vendor setting **Release every 6 hours** pauses the clock. A push of 20+ commits, or of
  none, still builds.

## What one run does

0. **Order**: test portals, clients oldest first, then up to 2 new portals (none while
   a test portal fails). Nothing starts after 12 min; a throw stops one portal only.
   No `OLTREM_FLEET_FIRST`: nothing updates and the run goes red. Release now goes in waves:
   the test portals (else the first 10%), a health check, then 25% at a time, the check between
   waves. A failed check or update stops the run, names the portal, and holds the rest.
1. **Finds the portals**: in every account the key opens, a database `<worker>-db` whose Worker has
   `CLIENT_ID` `<worker>`. Anything else is left alone.
2. **Reads each portal's choices**: the `build_choices` row of its `oltrem_meta`, written by every
   `npm run deploy`; for an older portal, its running Worker's `PUBLIC_HOST` and whether it has
   Mail's sending binding (its name from the Worker's until a deploy records the real one).
3. **Test portals first**: the Workers in `OLTREM_FLEET_FIRST`. If one fails or is not found, no
   client is touched.
4. **Once a day for clients** (the owner's pick): a client released less than 20 hours
   ago says `waiting` and when it is due (`fleet_released_at`); the next run brings it the
   runs' changes. Test portals get every run; Release now releases every client, in waves (step 0).
5. **Moves a master key nobody holds**: a portal on the `KEK` Worker secret gets a new stored key and
   is released to bind it; the old secret goes once no data key names it (`fleetKek`).
6. **Skips what is current**: a fingerprint of `packages`, `modules`, `vendor`, `templates/client`
   and the choices is kept after a good update; a docs-only push updates nobody.
7. **Updates the rest**: copies the client template to `.fleet/`, writes the choices (with its
   add-ons) and runs `oltrem release` (restore point, migrations, deploy, health check, step back);
   the database is never stepped back (kit migrations only add). Each write leaves an Audit log row
   (actor Fleet). On a portal's own address it keeps the zone rule `oltrem_hooks` (30 calls to
   `/hooks/` in 10 s, a client's own rule kept), gives the portal's key Zone WAF Edit for
   `oltrem_keys` (oltrem_meta `edge`) and Access: Audit Logs Read (`access_log`).
8. **Links the sign-in service**: `oltrem-relay`'s address fills each empty "Sign-in service"
   setting (a set value is kept); the relay's `RELAY_PORTALS` and each team's `note:<team>:<host>`
   are rewritten when the portal list changes (`relay_mark`). Two relays turn the build red.
9. **Links the brand CDN** alike: `oltrem-brand`'s domain fills each empty `settings.brand_cdn`.
10. **Says how it went**: the accounts reached, then a line per portal (`updated`, `unchanged`,
   `off`, `held`, `failed`) with its steps. Red when a portal failed or was held, a door or Vendor
   could not be set, or none was found; a failure is a row in the portal's Deployments and, with
   the GitHub token, an issue `Fleet: <worker> did not update`, closed by the next good run.

**Kept out**: `autoUpdate` false in `build_choices`, or a repository with its own modules (`ownModules`), which stays on `npm run deploy`.

## A new client

The client adds the Vendor as Super Administrator and a card. The next run (the 6-hour clock, Release now, or Retry)
installs only the accounts `OLTREM_FLEET_NEW` lists, one line each: `account id | client name |
Vendor email` (the portal is named after the client, `acme-portal`; a name another portal has gets a
number, `acme-2-portal`). No account is found by itself, and `account id | skip` is only a note. R2 must be on, and a Zero Trust organization is made when missing. Then it installs as `npm run deploy` would (workers.dev address, master key, the portal's own key, database, deploy, health check, Vendor, alerts, backup settings, Access door); a stopped run carries on, and each release keeps the door.

- **The client's account needs a card on file**: R2 stays off without one; the run says so.
- **The backup key is the Vendor's**: after the first sign-in, Backups, Download the backup key.
  The portal keeps only the public half; the file is the only way to open a copy, so no private key
  passes through a build.
- **One Builds connection only**: never connect the kit to Workers Builds inside a client's account.

## The one-time setup

The keys live only in Cloudflare's build secrets.

1. **Be a member of every client's account**: Manage Account, Members, Administrator. An account the
   Vendor cannot open stays on `npm run deploy` by hand.
2. **Have a test portal**: `npm run deploy` from `templates/client`, in your own account.
3. **Make two fleet keys** under My Profile, API Tokens, Custom token (not an account's own API
   Tokens page, which reaches one account only). Both: Account Resources the accounts with portals, or
   All (the fleet acts only on portals and `oltrem-relay`); Zone Resources All zones; TTL at least a year.
   - **`OLTREM_FLEET_UPDATE_TOKEN`**, used by every update: Account: Workers Scripts Edit, D1
     Edit, Workers KV Storage Edit, Workers R2 Storage Edit, Queues Edit, Account Secrets Store
     Edit (binds and moves a portal's master key), Account Settings Read. Zone: Workers Routes
     Edit. User: Memberships Read, User Details Read.
   - **`OLTREM_FLEET_INSTALL_TOKEN`**, used only where a portal's own key, door or zone rule is
     set: Account: Account API Tokens Edit, Access: Apps and Policies Edit, Access: Organizations,
     Identity Providers, and Groups Edit. Zone: Zone WAF Edit.
   - The old `OLTREM_FLEET_TOKEN` (both in one) still works until these are set; the run says so.
4. **Connect the kit once**: Workers and Pages, Create, Import a repository, the kit, project
   `oltrem-fleet`:
   - Branch `main`, root `/`; build `npm run build`; deploy `npm run oltrem -- fleet`;
     build watch paths: include only `.no-push-builds` (no such file), so no push builds.
   - `OLTREM_FLEET_UPDATE_TOKEN` and `OLTREM_FLEET_INSTALL_TOKEN` (secrets, the two keys; the old
     `OLTREM_FLEET_TOKEN` stays a fallback); `OLTREM_FLEET_FIRST` (required: the test portal's Worker,
     commas for several); `OLTREM_FLEET_NEW` (optional: the accounts to install); optional `OLTREM_FLEET_GITHUB_TOKEN` (fine-grained, Issues read and write on the
     kit only), `OLTREM_FLEET_REPO` (`owner/name`) and `OLTREM_FLEET_VENDOR` (secret, the Vendor's
     email, set on every portal, else copied from one; more addresses after commas are named there as
     Vendors); `OLTREM_FLEET_HOOK` (secret, this build's deploy hook on `main`, called by the test portal).
5. **Try it**: the test portal's Deployments, Release now (or Cloudflare's Retry); the log lists every portal. `npm run oltrem -- fleet --check` with
   the key set says the same, changing nothing.

**The update key** deploys Workers and changes their databases, storage and queues only; **the install key** adds zone rules, Access apps and account keys (never members, billing or DNS). Rotation is in the [token registry](tokens.md).

Tests: `packages/cli/test/fleet.test.ts`, `fleet-install.test.ts`, `fleet-safer.test.ts`.
