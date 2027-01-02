---
title: "The fleet: every 6 hours the kit's changes reach every client's portal"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [packages/cli/src/fleet.ts; packages/cli/src/fleet-release.ts; packages/cli/src/fleet-relay.ts; packages/cli/src/fleet-install.ts; packages/cli/src/choices.ts; packages/cli/src/release.ts; Cloudflare Workers Builds documentation, read 2026-11-11; the owner's choices of 2026-11-11, 2026-12-04, 2026-12-05 and 2026-12-21; Workers Builds limits, read 2026-12-05; build watch paths and deploy hooks, read 2026-12-21; modules/github/src/github.ts]
---

# The fleet

> **In plain words.** Every 6 hours the test portal starts one build in the Vendor's account: the
> test portal first, then each client due (once a day) with tested code the test portal has run a
> while. Each update saves a restore point, migrates,
> deploys, checks the portal answers, and steps back when it does not.

The kit is connected once, to the Vendor's account, and reaches the clients' accounts with the keys.
It uses the Vendor's free build minutes (3,000 a month, 20 a build); a portal takes one to two.

## When it runs (2026-12-21)

Only a push that changes `verified.json`, a merge train's stamp, builds (step 4's watch paths), to
save build minutes:

- **Every 6 hours** the test portal's job `github.release` calls the deploy hook
  (`OLTREM_FLEET_HOOK`, handed over as `fleet_hook`, sealed there). A run
  with nothing new updates nobody.
- **Release now** (the test portal's Deployments page, `github.release.run`, the Vendor only)
  marks `fleet_release_asked` and calls the hook; that run releases every client in waves and
  clears the mark.
- The Vendor setting **Release every 6 hours** pauses the clock.

## Take back a release (2026-12-23)

**Take back** on the test portal's Deployments page (the Vendor only, within 7 days; the same right
as Release now) marks `fleet_back_asked`, with the release the page named, and calls the hook. That
run releases nothing (`fleet-back.ts`): each portal on the test portal's build goes back to the
version from before that build first came (its `release_points`), in seconds; the others stay. It
reads `/healthz`, writes `fleet.back` in the audit log and lists the older build on Deployments,
which then offers the release before. Selected twice for one release, it goes back once.

- **No data changes**: migrations only add, so the version before runs on the newer database.
- **The kit is held** (`fleet_back_kit`) from every portal until main has another, or Release now.
- **What stops it**: Cloudflare refuses a version from before a change of Durable Object classes, and
  the approval check stops a build whose newest commit is not approved. The fix is a new release.
- **Test portal unreachable**: Cloudflare, Workers, `<worker>`, Deployments, Roll back does one portal.

## What one run does

0. **Order**: test portals, clients by last try (release or `fleet_failed_at`), then up to 2 new portals (none while
   a test portal fails). Nothing starts after 12 min, a portal gets 5; a throw stops one portal only.
   No `OLTREM_FLEET_FIRST`: nothing updates and the run goes red. Release now goes in waves:
   the test portals (else the first 10%), a check, then 25% at a time, a check between. A failed
   test portal, or two clients, hold the rest; clients out of time keep it and start the next run.
1. **Finds the portals**: in every account the key opens, a database `<worker>-db` whose Worker has
   `CLIENT_ID` `<worker>`.
2. **Reads each portal's choices**: the `build_choices` row of its `oltrem_meta`, written by every
   `npm run deploy`; for an older portal, its running Worker's `PUBLIC_HOST` and Mail binding. The
   Vendor's ticks on Features win: `build_addons`, `build_mail`. The Vendor's own portal has `clients`
   and `vps` too, and the server console when that Worker runs there.
3. **Test portals first**: the Workers in `OLTREM_FLEET_FIRST`. If one fails or is not found, no
   client is touched. Clients get only a kit `pnpm verify` passed (`verified.json`, from
   `scripts/stamp-verified.mjs`), once a test portal has run it 30 min, answers and met no new
   server error on it (its open `error.` alerts; resolving one there ends the wait); a new portal
   too. The run then brings `github.release` forward, so waiting clients go about 35 min later;
   three such runs in a row (`fleet_waits`) are red. Release now skips the wait, not the verify.
4. **Once a day for clients**: one released in the last 20 hours says `waiting` and when due (`fleet_released_at`). Test portals get every run.
5. **Moves a master key nobody holds**: a portal on the `KEK` Worker secret gets a new stored key and
   is released to bind it; the old secret goes once unused (`fleetKek`). `npm run deploy` too.
6. **Skips what is current**: a hash of `packages`, `modules`, `vendor`, `templates/client`,
   the lockfile and the choices is kept after a good update.
7. **Updates the rest**: copies the client template to `.fleet/`, writes the choices (with its
   add-ons) and runs `oltrem release` (restore point, migrations, deploy, health check, step back);
   the database is never stepped back. Each write is in the Audit log
   (Fleet). On a portal's own address it keeps the zone rule `oltrem_hooks` (30 calls in 10 s
   to open paths but `/ui`, the sign-in service's too in its zone, a client's rule or sites added by hand kept), gives its key Zone WAF Edit for
   `oltrem_keys` (oltrem_meta `edge`), Access: Audit Logs Read (`access_log`) and Users Write (`second_step_right`); with Mail ticked,
   also Email Routing Addresses Edit, DNS and Email Routing Rules Edit on its own domain alone.
   It gives Cloudflare's sign-in page the portal's look (name, colours, logo; `sign_in_look`),
   only the footer (`/back-in`) if designed, nothing if it serves other apps (Cloudflare's aside); a failure is a note.
   It keeps the account's sign-in length at 24 h where all Access apps are the kit's, and tells of
   TLS under 1.2 (`fleet-door-checks.ts`).
   The door asks Owners for a second step (`door-second-step.ts`), takes the allowed places
   (`door-places.ts`) and `iam.sign_in_with`, in an unchanged run too on a change.
   The portal's key unlike [the registry](tokens.md), or old, is said in the run's notes
   (`fleet-key-rights.ts`).
8. **Links the sign-in service**: `oltrem-relay`'s own domain (else its workers.dev address, which may be off) fills each empty "Sign-in service"
   setting (a set one stays); the relay's `RELAY_PORTALS` and each team's `note:<team>:<host>`
   are rewritten when the portal list changes (`relay_mark`). Only in the test portal's account; unread, doors keep their logins.
   A verified kit first makes a missing spare sign-in key of the relay;
   new relay code is deployed (`relay_kit`), reads `/ready`, and steps back if a service is lost.
9. **Links the brand CDN** alike, same account: `oltrem-brand`'s domain fills each empty `settings.brand_cdn`.
10. **Says how it went**: the accounts reached, then a line per portal (`updated`, `unchanged`,
   `late`, `off`, `held`, `failed`) with its steps. Red when a portal failed or held, a door or Vendor
   could not be set, none was found, a client of the last run is gone (`fleet_known`), or a fleet key ends within 7 days (said from 30); a failure is a Deployments row and, with the GitHub token, an issue
   `Fleet: <worker> did not update`, closed when a run leaves it current.

11. **Reads every portal for Client portals** (`fleet-view.ts`): a read-only query each, five at once,
   60 s in all: counts, states and dates, 7 days of the kit's own errors (title and code, never the message), and its use
   (`fleet-usage.ts`: this month and the last by day, a total a month). A changed choice of what stops at the plan is written to the client's `settings.plan_stop`. Kept in the test portal's `oltrem_meta` (`fleet_client:*`, `fleet_run`; a day old with Release every 6 hours on, it raises `fleet.stopped`). The first run switches `clients.watch` on; an off stays.
   Oltrem's own automation templates are copied to each portal (`fleet-templates.ts`).
   Then each portal's new security events are copied there and older copies checked against its log (`fleet-security-log.ts`); a failure of either is only a note.

**Kept out**: `autoUpdate` false in `build_choices`, or a repository with its own modules (`ownModules`), which stays on `npm run deploy`.

## A new client

The client adds the Vendor as Super Administrator and a card. The next run (the 6-hour clock, Release now, or Retry)
installs only the accounts `OLTREM_FLEET_NEW` lists, one line each: `account id | client name |
Vendor email` (the portal is named after the client, `acme-portal`; a name another portal has gets a
number, `acme-2-portal`). `account id | skip` is only a note. A line ending in `| second` installs beside a portal the account has. R2 must be on; a Zero Trust organization is made when missing. Then it installs as `npm run deploy` would (workers.dev address, master key, the portal's own key, database, deploy, health check, Vendor, alerts, backup settings, the whole Access door); a stopped run carries on (one missing `fleet_install_done` is finished next run), and each release keeps the door.

- **The client's account needs a card on file**, or R2 stays off.
- **The backup key is the Vendor's**: after the first sign-in, Backups, Download the backup key,
  the only way to open a copy.
- **One Builds connection only**: never one inside a client's account.
- **Two portals in one account** share its daily limits, usage figures, 10 databases, sign-in page (it then names no
  company, its address and the workers.dev one stay the first's) and second steps, and each one's key opens every database there: only for clients who may see each other's data.

## The one-time setup

The keys live only in Cloudflare's build secrets.

1. **Be a member of every client's account**: Manage Account, Members, Administrator. An account the
   Vendor cannot open stays on `npm run deploy` by hand.
2. **Have a test portal**: `npm run deploy` from `templates/client`, in your own account.
3. **Make two fleet keys** under My Profile, API Tokens, Custom token (an account's own page reaches one account only). Both: Account Resources the accounts with portals, or
   All (the fleet acts only on portals and `oltrem-relay`); Zone Resources All zones; TTL a year.
   - **`OLTREM_FLEET_UPDATE_TOKEN`**, used by every update: Account: Workers Scripts Edit, D1
     Edit, Workers KV Storage Edit, Workers R2 Storage Edit, Queues Edit, Account Secrets Store
     Edit (binds and moves a portal's master key), Account Settings Read. Zone: Workers Routes
     Edit. User: Memberships Read, User Details Read.
   - **`OLTREM_FLEET_INSTALL_TOKEN`**, used only where a portal's own key, door or zone rule is
     set: Account: Account API Tokens Edit, Access: Apps and Policies Edit, Access: Organizations,
     Identity Providers, and Groups Edit. Zone: Zone WAF Edit.
   - wrangler never sees `OLTREM_FLEET_*`, only one account's key.
4. **Connect the kit once**: Workers and Pages, Create, Import a repository, the kit, project
   `oltrem-fleet`:
   - Branch `main`, root `/`; build `test -n "$RELEASE_GATE" && node -e "$RELEASE_GATE" && pnpm install --frozen-lockfile && npm run build`; deploy `npm run oltrem -- fleet`;
     build watch paths: include only `.no-push-builds` (no such file) and `verified.json`.
   - `OLTREM_FLEET_UPDATE_TOKEN` and `OLTREM_FLEET_INSTALL_TOKEN` (secrets, the two keys); `OLTREM_FLEET_FIRST` (required: the test portal, `worker@account id`,
     commas for several; the id keeps another account from passing for it); `OLTREM_FLEET_NEW` (optional: the accounts to install); optional `OLTREM_FLEET_GITHUB_TOKEN` (fine-grained, Issues read and write on the
     kit only), `OLTREM_FLEET_REPO` (`owner/name`) and `OLTREM_FLEET_VENDOR` (secret, the Vendor's
     email, set on every portal, else copied from one; more addresses after commas are named there as
     Vendors); `OLTREM_FLEET_HOOK` (secret, this build's deploy hook on `main`, called by the test portal).
   - **The approval check**: GitHub access alone must not reach the keys, so nothing of the
     repository runs before it. `SKIP_DEPENDENCY_INSTALL` = `1`; `RELEASE_GATE` is a short script, kept
     only there: it stops the build unless `git rev-parse HEAD^{tree}` is in `release_approved`
     (`oltrem_meta` of the test portal's bound `DB`, commas between, the last five). Whoever pushes writes
     it first, with the Vendor's Cloudflare account; `not approved: <tree>` in the log names one.
5. **Try it**: the test portal's Deployments, Release now (or Cloudflare's Retry); the log lists every portal; `npm run oltrem -- fleet --check` changes nothing.

**The update key** deploys Workers and changes their databases, storage and queues only; **the install key** adds zone rules, Access apps and account keys (never members, billing or DNS). Rotation is in the [token registry](tokens.md).

Tests: `packages/cli/test/fleet*.test.ts`.
