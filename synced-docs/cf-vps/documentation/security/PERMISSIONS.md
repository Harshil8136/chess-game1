---
title: "cf-vps Permissions"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-25
verified_against: [code]
owner: harshil
related_code: [contract/capabilities.ts, contract/signing.ts, contract/actions.ts, contract/bridge.ts, contract/terminal.ts, src/access/policy.ts, src/access/save.ts, src/gateway/target.ts, src/agent/proxy.ts, agent/src/server.ts, agent/src/limits.ts, src/ui/pages.ts]
related_docs: [../architecture/OVERVIEW.md, ../features/ACTIONS.md, ../features/CONSOLE.md, ../features/RESTORE-TESTS.md, ../reference/API-ROUTES.md]
tags: [security, permissions, capabilities, rbac]
---

# cf-vps Permissions

> **TL;DR (non-technical):** What a person can do on the server console is a list of small
> permissions, set by role and adjusted per person, and the most dangerous ones only the owner
> and the vendor can ever hold. Vendor support holds every one, always. Every change is checked
> in the portal's private service, on the server's agent and by the root script that makes it.
> Whoever holds a permission may use it: nobody is asked to sign in again or type a code.

## The catalog

`contract/capabilities.ts` is read by the Worker, the agent and the console. Classes: `read`
(looks), `operate` (routine change), `admin` (high impact). Holders: **O** Owner, **V** Vendor
support, **A** Admin. **Floor** means only Owner and Vendor support can ever hold it.

| Capability | Class | What it allows | Default | Floor |
|---|---|---|---|---|
| `host.view` | read | Overview, metrics, processes, services, timers, packages, storage, network, history, diagnostics | O V A | no |
| `logs.view` | read | System journal and live tail (login and sudo sources also need `security.view`) | O V A | no |
| `files.view` | read | Browse and preview files the agent can read; secrets always refused | O V | no |
| `files.download` | operate | Download files up to 200 MB | O V | no |
| `files.write` | operate | Upload, create folders, rename, delete, only in app source and config folders and the share folder | O V | no |
| `security.view` | read | Posture, who is logged in, alerts, login sources in Logs, log storage usage | O V | no |
| `audit.view` | read | Every session, command, sudo and config change on record | O V | yes |
| `sessions.replay` | read | Replay recorded terminal sessions | O V | yes |
| `api.raw` | read | Raw read-only JSON explorer | O V | no |
| `services.control` | operate | Start, stop, restart allow-listed services (never SSH, the tunnel, the audit pipeline or the agent) | O V | no |
| `packages.update` | operate | Refresh package lists, install updates (no removals) | O V | no |
| `apps.deploy` | operate | Deploy apps from their manifests | O V | no |
| `apps.control` | operate | Start, stop, restart, pause, resume apps, groups and members | O V | no |
| `apps.manage` | admin | Block, resources, version, keys, install an update, reset ([ACTIONS](../features/ACTIONS.md)) | O V | no |
| `apps.bridge.view` | read | Read a private app's panels through the [bridge](../reference/API-ROUTES.md#the-admin-bridge), as the app decides; not audited | O V | no |
| `apps.bridge.operate` | operate | Everyday changes in those panels (with view); recorded | O V | no |
| `apps.bridge.admin` | admin | What the app marks admin (with view); recorded | O V | no |
| `restore.test` | admin | Stage a backup copy, start or cancel a restore test ([RESTORE-TESTS](../features/RESTORE-TESTS.md)) | O V | yes |
| `jobs.run` | operate | Run now, stop, restart, pause, resume jobs ([JOBS](../features/JOBS.md)) | O V | no |
| `jobs.manage` | admin | Block, limits, schedules, job keys, code-test tokens and choice | O V | no |
| `host.reboot` | admin | Reboot (one-minute delay, cancellable) | O V | yes |
| `retention.manage` | admin | Change how long each kind of log is kept, within fixed limits | O V | yes |
| `logs.purge` | admin | Delete stored logs; never today, never the locked R2 copy | O V | yes |
| `terminal.ops` | operate | Shell as unprivileged `vps-ops` through a 60-second certificate; recorded | O V | no |
| `terminal.admin` | admin | Shell as `vps-admin` (sudo), and Start and Stop Claude as that account; recorded, each opening alerts. No root password: these checks stand in for it; sudo input is recorded once the `80-terminal sudoers` step is applied ([AUDIT-PIPELINE](AUDIT-PIPELINE.md)) | O V | yes |
| `browser.view` | read | See the screen of Claude's Chrome, whatever page is open in it, and its site list | O V | yes |
| `browser.control` | admin | Its mouse and keyboard, start, stop, site list (with view); recorded, never what is typed | O V | yes |
| `access.view` | read | See who holds what | O V | no |
| `access.delegate` | admin | Give or take away what you hold, for people below you ([Delegation](#delegation)) | O V A | no |
| `access.manage` | admin | Change role defaults and per-person grants | O V | yes |

## Roles

`vendor_support` and `owner` hold all 30. `admin` holds `host.view`, `logs.view` and
`access.delegate`. `manager`, `staff` and `viewer` hold none. The role comes from cf-admin in
the actor header. These are code defaults; a saved policy can
change any role, but never adds a floor outside `FLOOR_ROLES` and never changes Vendor support.

**Vendor support holds everything** (`ALL_CAPABILITIES_ROLE`). `can()` and `roleHas()` say yes
before reading the policy, so no role list, deny or role move narrows it, and a new
capability is held at once. Every save writes its list in full and a shorter one is refused. Its
person view answers `mayEdit: false`.

## How a decision is made

`can()` in `src/access/policy.ts`, in order:

1. An unknown capability is refused. A system actor holds nothing except the jobs below.
2. Vendor support: yes, whatever follows.
3. A floor is refused unless the role is Owner or Vendor support.
4. A per-person **deny** wins over everything after it, even on an expired grant.
5. A power **given for a while** (`temporary`) grants it until its own end, whatever the
   grant's `expiresAt`.
6. A per-person **allow** grants it unless the grant has expired.
7. Otherwise the role's list: the stored one, or the code default for a capability the stored
   policy predates.

**System jobs** (cf-admin's) get only what `SYSTEM_JOB_READS`, `SYSTEM_JOB_ACTIONS` and
`SYSTEM_JOB_BRIDGE` name; all else is refused.

| Job | May |
|---|---|
| `health-checks` | Read `diagnostics` (`host.view`) |

No job may start an action or read an app's bridge: the two lists are empty since 2026-12-25, when
cf-admin's WhatsApp Chatbot section and its three jobs were removed
([record](../records/2026-12-25-chatbot-permissions-removed.md)). The Worker and the agent still check them.

## Stored policy and per-person grants

One row, `vps:access` (schema `cf-vps/access@1`), in cf-admin's settings table. No row: code
defaults. An invalid row fails the request; nothing falls back. The Worker caches it for 30
seconds. A save reads it fresh, as do `FRESH_POLICY_ROUTES`: every change except typing into,
resizing or closing an open terminal, and every read a floor guards. So a removed power stops
those at once and everything else within 30 seconds.

An open connection is checked only when it opens: removing a power ends no terminal or live
log or metrics view. A terminal ends after 10 idle minutes or 30 in all (at most 2 per
person, 4 in all); a live view lasts while its page is open.

| Rule | Value |
|---|---|
| A grant holds | `allow`, `deny`, optional `expiresAt`, `note`, `temporary`, `userId`; the save stamps `grantedBy` and `grantedAt` |
| People with a grant | At most 50 |
| Longest grant | 366 days ahead; a past date is refused |
| Powers for a while | At most 90 days ahead, optional note; an ended one is dropped at the next save; never a floor |
| Note length | 200 characters |
| Floor in `allow` | Refused: a floor follows the role |
| Floor in `deny` | Allowed, to switch one person off (never Vendor support) |
| Roles a save leaves alone | Written out in full as each role resolves now, so no capability silently drops |
| Lock-out guard | Owner or Vendor support must keep `access.manage`, and a save cannot remove it from the person saving |
| Concurrency | Compare-and-swap on the revision; a stale save is a conflict |

People are edited on the Access page (`access.view` to read, `access.manage` to save) and in
cf-admin's Access Center, through one API. Each save returns an `x-vps-audit` line
for cf-admin's activity log (`~cap until …` a power given, `-~cap` one taken away).

**Powers for a while** are requested and approved in cf-admin, which saves them as
`temporary` under the same rules. The Access page lists them and keeps them when a
grant is edited; a deny ends one early. A grant past its end keeps only its denies and running
powers, or is dropped. A build that does not know the field drops it on save: a power ends
early, never late.

### A grant belongs to one account

A grant saved from the Access Center is bound to the cf-admin account: cf-admin puts the account
id in `x-vps-target` and the save stores it as `userId`. An id in the body is ignored; a save
naming none keeps the stored one. `grantFor()` gives the grant only to that account, so a later
account with the same email starts from its role, without the old allows or denies, and the
Access Center shows no grant. Its first save replaces the old grant; the activity line says
`removed (an earlier account with this email)`, and delegation counts every capability in the
new grant as given.

A grant without `userId` (older, or from the Access page) counts for whoever has that email.
The Access page keeps the `userId` of grants it saves. Whatever can
write the settings row can write any grant; guarding it is cf-admin's database's job.

### One capability's default role

`POST /api/access/role` with `{ rev, capability, minRole }` (needs `access.manage`) gives the
capability to `minRole` and every role above it, and takes it from every role below. Other
capabilities and personal grants stay (an ended grant is trimmed as above). A floor, an unknown
capability or role, or a bad `rev` is 400; a stale `rev` is 409 `conflict`. It is validated and
guarded like any save, lists only real changes, and its audit line ends `via=role`.

## Delegation

The ladder, highest first: vendor support, owner, admin, manager, staff, viewer. A per-person
change from someone without `access.manage` is accepted only when all of these hold:

| Rule | Check, and `need` when it fails |
|---|---|
| Holds `access.delegate` | `access.delegate` |
| T1 trusted target | cf-admin names the person, with the role from its own user table, in `x-vps-target` (`{ v: 1, email, role, id? }`), which its gateway never forwards from a browser. Missing, malformed or naming someone else: `trusted_target` |
| T2 not yourself | `self` |
| T3 outrank | Actor strictly above the person, and nobody outranks Vendor support: `outranked` |
| T4 hold it | Every capability added to or removed from allow or deny, or given, ended or re-dated for a while, is held by the actor now. A new end date for the whole grant counts every capability on it; a new note counts none: `not-held:<cap>` |
| T5 not locked | No floor changes: `locked:<cap>` |

The save is then validated like any other; its audit line ends `via=delegate`. Viewing one person needs `access.view`, or `access.delegate` with T1 to T3 and
cf-admin's role for them. `GET /api/access/catalog` gives cf-admin every capability, each role's
level and defaults, and what the caller holds and may delegate; it names nobody else.

## No second sign-in

Holding a capability is enough: neither the Worker nor the agent looks at how long ago the
person signed in, and no code is asked for (owner's decision of 2026-12-26, which removed the
10-minute rule of 2026-10-15). What still stands is each capability, the floors, the red lines
and hourly limits below, the typed words, and the record and alert of every use. How a person
signs in, and how long that lasts, is the portal's own rule.

Typed words for actions are in the ACTIONS table, checked by the Worker and the agent. Deleting
a folder asks for its name (agent-checked). Shortening retention asks for `shorten`, in the
console only. Deleting one file, staging a copy, setting an app's key, a bridge admin call and
opening the admin terminal ask for no word.

### A second person, in cf-admin

For `retention.set`, when the person holds `retention.manage` and another active Owner or Vendor
support could approve, cf-admin first asks for a sign-in from the last 10 minutes, answers `202 second_person` and
holds the change; nothing reaches this Worker. Once approved it is sent as the approver, who is
checked here like anyone (capability, floor). With nobody to approve, it passes
at once. cf-admin owns the rule and its record.

## The agent's own red lines

The agent does not trust the signed list alone for `terminal.admin` (root terminal, Start and
Stop Claude), `host.reboot` and `browser.control` (Claude's Chrome): unless the signed role (`r`) is Owner or Vendor support it
answers 403, `need: owner_role` (`RED_LINE_CAPS`, `isFloorRole`), even if the Worker signed a
wider list by mistake.

## When a sign-in ends

A request is checked each time; a live connection (`STREAM_ROUTES`: terminal, Chrome's screen, live
logs, live readings) is checked once, when it opens. So where the portal says until when a sign-in
is known good, the agent closes that sign-in's live connections once the time passes
(`agent/src/sign-ins.ts`):

- The portal puts `until` (unix seconds, about three minutes ahead) beside `signedInAt` in the actor
  header, on every call. The Worker signs both on to the agent. A malformed one is `bad_actor`.
- Every later call with the same sign-in moves the time on, ten minutes ahead at most. While
  something live is open the console makes one small call a minute (`stillHere` in `src/ui/api.ts`).
- Signed out, no call gets past the portal: the time passes, and within five seconds the agent closes
  the connection and passes nothing more from it. Another device of the same person counts for itself.
- A terminal's session stays on the server until its own limits; signing in again reattaches it.

A portal that sends no `until` keeps the older rule: the connection's own limits end it. The second
console's portal is the one that sends it; cf-admin does not.

## Hourly limits

Per person, in any rolling hour (`HOURLY_LIMITS`): **6** admin terminal opens and Claude starts
together, **3** reboot requests. Stop Claude is never counted or held back. The agent counts a
use once it has passed every other check, then refuses with 429, `error: too_many`,
`need: hourly_limit` and when to try again. The count is kept in
`/var/lib/vps/metrics/limits.json`, so restarts and reboots do not reset it; if it cannot be
written, the agent logs why and counts in memory. The `vps-ops` terminal has no limit.

## Where it is enforced

| Layer | Check |
|---|---|
| cf-admin's gateway | Admits only a role and page settings that allow `/dashboard/vps`; refuses every change from a Viewer; holds changes until the server access notice is accepted; names the actor in `x-vps-actor` (signed once `CONSOLE_SIGNING_KEY` is set), and `x-vps-target` only from its Access Center |
| Console | Hides pages and disables buttons (`/api/me` lists capabilities) |
| Worker | With `CONSOLE_SIGNING_KEY` set, refuses unsigned identity headers (400 `bad_signature`, [OVERVIEW](../architecture/OVERVIEW.md#trust-boundaries)). Then `proxyToAgent` refuses with 403 and the capability before signing |
| Agent | Re-checks the route's capability from the signed list (headers alone are never trusted), then the red lines and hourly limits; closes live connections when their sign-in ends |
| Root script | Needs a fresh, unused ticket signed by the Worker for that exact unit ([ACTIONS](../features/ACTIONS.md#enforcement-chain)), then validates its target |
| Private app, via the bridge | Verifies the Worker's signature itself (public key mounted read-only, its own nonce store) and that the signed list holds the level's capability (`contract/bridge.ts`), so nothing on the server can call it as someone else |

The local preview signs with a dev key the agent limits to `read` capabilities
(`DEV_KEY_CAPS`), so a laptop can look but change nothing. `/api/me` still lists every held
capability (`preview: true`, with `agentCaps`). The Worker refuses agent
changes before signing, and access edits save to the local test database.

## Related

[CONSOLE](../features/CONSOLE.md) maps pages to capabilities, and
[API-ROUTES](../reference/API-ROUTES.md) maps routes.
