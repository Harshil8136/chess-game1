---
title: "Controlled Actions"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-25
verified_against: [code]
owner: harshil
related_code: [contract/actions.ts, contract/releases.ts, agent/src/cli/commands.ts, agent/src/cli/release.ts, agent/src/cli/run.ts, scripts/pack-releases.mjs, src/agent/releases.ts, agent/src/collectors/bridge.ts, contract/signing.ts, contract/logstore.ts, contract/jobs.ts, src/agent/proxy.ts, agent/src/server.ts, agent/src/actions.ts, agent/src/limits.ts, host/65-actions, src/ui/components/actions.tsx]
related_docs: [../security/PERMISSIONS.md, LOG-STORAGE.md, JOBS.md, RESTORE-TESTS.md, ../architecture/OVERVIEW.md, ../operations/HOST-MODULES.md]
tags: [feature, actions, polkit, systemd, enforcement]
---

# Controlled Actions

> **TL;DR (non-technical):** The console can change the server in only a fixed set of ways,
> each a named action with its own permission. The request is checked at every step on its way
> to the server. Risky actions ask you to type a confirmation word first. The riskiest also
> need a sign-in from the last 10 minutes.

## The actions

Defined in `contract/actions.ts` (`ACTIONS`); cf-admin's activity log uses the same ids.
**Fresh** means a cf-admin sign-in from the last 10 minutes, checked by the Worker and again by
the agent ([PERMISSIONS](../security/PERMISSIONS.md#fresh-sign-in)). An **app ref** is an app,
an app group, or a member as `<group>.<member>`.

| Action | Capability | Target | Typed confirmation | Fresh | Effect |
|---|---|---|---|---|---|
| `service.restart` | `services.control` | service unit | none | no | Restart it, if allow-listed |
| `service.start` | `services.control` | service unit | none | no | Start it, if allow-listed |
| `service.stop` | `services.control` | service unit | the unit name | yes | Stop it, if allow-listed |
| `packages.update` | `packages.update` | none | none | no | `apt-get update` |
| `packages.upgrade` | `packages.update` | none | `upgrade` | yes | Install updates; no removals, config files kept |
| `host.reboot` | `host.reboot` | none | `reboot` | yes | Reboot in one minute, cancellable on the host; Owner or Vendor support only, hourly limit |
| `app.deploy` | `apps.deploy` | app or group | none | no | Regenerate unit and site from the manifest, restart, health-check |
| `app.start` | `apps.control` | app ref | none | no | Start the container |
| `app.stop` | `apps.control` | app ref | the target | no | Stop it until started again or the server reboots |
| `app.restart` | `apps.control` | app ref | none | no | Restart the container |
| `app.pause` | `apps.control` | app ref | none | no | Freeze its processes: memory kept, no CPU, no answers |
| `app.resume` | `apps.control` | app ref | none | no | Unfreeze it |
| `app.block` | `apps.manage` | app ref | the target | no | Stop and mask it, so nothing starts it until unblocked |
| `app.unblock` | `apps.manage` | app ref | none | no | Unmask and start it |
| `app.resources` | `apps.manage` | ref, memory, CPU cap, weight | none | no | Change its caps live, and in its manifest and unit |
| `app.image` | `apps.manage` | ref, image digest | `upgrade` | yes | Pin an exact image version; rolls back if unhealthy |
| `app.secret` | `apps.manage` | ref, key name, stage id | none | yes | Write one key the manifest allows (write-only) |
| `app.release` | `apps.manage` | app, version, sha256, stage id | none | yes | Install the newer version built into the console |
| `app.reset` | `apps.manage` | app group | the target | yes | Empty a resettable group and start it as new |
| `logs.purge` | `logs.purge` | dates and kinds | `delete` | yes | Delete stored log files of past days |
| `logs.vacuum` | `logs.purge` | days | `delete` | yes | Delete journal files (and their recordings) older than N days |
| `retention.set` | `retention.manage` | key and days | none | yes | Change how long one kind of log is kept |
| `job.run` | `jobs.run` | job | none | no | Run a job now; it waits its turn ([JOBS](JOBS.md)) |
| `restore.start` | `restore.test` | `restore_test:<stage>` | `restore` | yes | Restore-test a staged copy ([RESTORE-TESTS](RESTORE-TESTS.md)) |
| `restore.cancel` | `restore.test` | `restore_test` | none | no | Stop the restore test; remove its container, work space and staged files |
| `job.stop` | `jobs.run` | job | none | no | Stop the run; recorded `cancelled`, no alert |
| `job.restart` | `jobs.run` | job | none | no | Stop the run, then start a new one |
| `job.pause` | `jobs.run` | job | none | no | Stop its schedule; Run now still works |
| `job.resume` | `jobs.run` | job | none | no | Restart its schedule |
| `job.block` | `jobs.manage` | job | the job name | no | Mask its run unit and timer until unblocked |
| `job.unblock` | `jobs.manage` | job | none | no | Unmask; the timer starts unless paused |
| `job.limits` | `jobs.manage` | job and limits, or `reset` | none | no | Override limits from its next run |
| `job.schedule` | `jobs.manage` | job and pattern, or `repo` | none | no | Override its schedule |
| `tests.token` | `jobs.manage` | token name, stage id | none | yes | Keep a code-test GitHub token (write-only) |
| `jobs.secret` | `jobs.manage` | job or `*`, key name, stage id | none | yes | Keep a job's key (write-only) |
| `tests.untoken` | `jobs.manage` | token name | the name | no | Delete a code-test GitHub token |
| `tests.plan` | `jobs.manage` | repositories and test kinds | none | no | Choose what the code tests test, nightly or for one run |
| `claude.start` | `terminal.admin` | none | none | yes | Start Claude as `vps-admin` and keep it on; hourly limit |
| `claude.stop` | `terminal.admin` | none | none | no | Stop Claude and keep it off; never rate-limited |
| `browser.start` | `browser.control` | none | none | yes | Start Claude's Chrome and keep it on, after a reboot too |
| `browser.stop` | `browser.control` | none | none | no | Close it and keep it off; its sign-ins are kept |
| `browser.allow` | `browser.control` | site | none | yes | Let it open one more site and its subdomains |
| `browser.block` | `browser.control` | site | none | no | Take a site off its list |

**Targets and values** are checked by `checkActionRequest`; the parsers it calls in `contract/`
state the exact forms. An action that takes no target refuses one.

| Target | Limits (parser) |
|---|---|
| Service unit | A `.service` name, at most 120 characters, not protected |
| `app.resources` | Memory 32M to 6G, CPU cap 5 to 100% of the whole server (100 is no cap), weight 1 to 10000 (`parseAppResources`) |
| `browser.allow`, `browser.block` | A plain host name with a dot, at most 100 characters, never an address of numbers (`isBrowserSite`); the sites Claude signs in with cannot be removed |
| `job.limits` | Memory 16M to 20G, up to 4 cores, time 10s to 4h, wait 30s to 4h, retries 0 to 2 (`parseJobLimits`); jobs in the shared jobs slice still hold 3G together |
| `job.schedule` | Fixed patterns only, never more often than every 5 minutes, UTC (`parseScheduleTarget`) |
| `logs.purge` | Never today, at most 400 days, known kinds (`parsePurgeTarget`) |
| `logs.vacuum`, `retention.set` | 1 to 3650 days; each retention key has its own limits ([LOG-STORAGE](LOG-STORAGE.md)) |
| `tests.plan` | `once_` applies only to the next console run within 60 minutes (`parseChoiceTarget`, `contract/tests.ts`) |

Only `app.secret`, `app.release`, `tests.token` and `jobs.secret` take a `value`, in the body:
a secret is one line of 1 to 8192 characters and `DATABASE_URL` is refused (`vps db create` owns
it), a job key is 8 to 4096 printable characters with no space, and a test token must be a
GitHub token.

**Errors:** `unknown_action`, `bad_target`, `protected`, `confirm_required`, `includes_today`,
`range_too_long`, `out_of_range`, `bad_value`; from the agent also `bad_json`, `bad_stage`,
`bad_ticket` (no ticket for exactly this unit) and 502 `action_refused` (the unit did not start).
Refusals carry `need`: the capability, `fresh_sign_in`, `system_job_action`, or from the agent
`owner_role` (403) and `hourly_limit` (429), with a plain message shown beside the button.

**The allow-list** (`host/65-actions/files/etc/vps/actions/services.allow`) names only services the server runs;
nginx, PostgreSQL and its nightly dump left it on 2026-12-25.

**Protected units** are refused whatever the allow-list says: SSH, auditd, Vector, the agent,
the terminal signer, Claude, the tunnel connector, dbus, polkit, `systemd-*`, user and getty
instances, and the action units (`isProtectedUnit`).

## Enforcement chain

| # | Where | What it checks |
|---|---|---|
| 1 | Console | Hides or disables the button without the capability; asks for the typed word |
| 2 | Worker (`proxyToAgent`) | The route needs `host.view`; `checkActionRequest`; the action's own capability; fresh sign-in where required. It adds the ticket for exactly this unit, signs the body hash (so the agent runs exactly this body), and signs the actor with role and sign-in time |
| 3 | Agent (`actions/run`) | Verifies signature and nonce, repeats `checkActionRequest` and the capability check, then from the signed actor: the Owner or Vendor support role for a reboot and Claude, the fresh sign-in (refused if missing, old or over a minute ahead), a ticket naming this unit, and the hourly limits. It starts the unit with `systemctl start --no-block` as its unprivileged user; the job id is the systemd invocation id |
| 4 | polkit rule | The agent user may only start units named `vps-act-*` (fixed oneshots, and templates with a restricted instance name). Every other verb, unit or polkit action is denied |
| 5 | Root oneshot unit | `vps-act-ticket.mjs` checks the ticket, then a fixed script validates its target again. `vps-act-svc` allows a unit only if it is a platform app unit or listed in a root-owned allow-list, never a protected one. The app controls run `vps act <verb>:<target>` (`vps-act-app@.service`), which accepts only `APP_VERBS`, a valid ref, bounded resources, a digest or a listed key, and refuses to start, restart, pause or deploy a blocked app |

Skipping a layer still meets the ones after it: the agent trusts only what the Worker signed,
and no action unit runs without the Worker's ticket.

## Action tickets (the host trusts the Worker, not the agent)

polkit lets the agent account start every action unit, so the units do not trust the agent. For
each console action the Worker signs a ticket (`contract/action-ticket.ts`): valid for 60
seconds, single use, naming the exact unit, the person and the request. The agent writes it to
its runtime folder and starts the unit. Every action unit first runs `vps-act-ticket.mjs` as
root (`ExecStartPre`), which checks the signature (against the Worker's production key only,
never the laptop dev key), the unit, the time and the nonce. A pass logs who asked; anything
else stops the unit before it runs. The server holds no signing key, so even a compromised agent
cannot delete logs, change retention, reboot, upgrade or touch services by itself. The module's
live test proves both refusals.

## Jobs and the audit trail

- `actions/run` returns `{ unit, job }`. `actions/job` with that pair returns the state
  (`running`, `succeeded`, `failed`, `superseded`, `unknown`), exit status and that
  invocation's journal lines. Only `vps-act-*` units can be read.
- The agent logs every request with the person's email and sets `x-vps-audit` (action id,
  `target=`, `job=`), which the Worker passes on and cf-admin records in its activity log.
- Purge and retention scripts' journal lines are classed `security` and raise a `log_purge`
  alert ([AUDIT-PIPELINE](../security/AUDIT-PIPELINE.md)).

## Host side (`65-actions`)

The module installs the root scripts, the oneshot units (`vps-act-<verb>` and `vps-act-<verb>@`),
the service allow-list and the polkit rule. A test (`test/host-units.test.ts`) checks that each
templated unit passes the unescaped instance (`%I`), since the Worker escapes unit names
(`escapeUnitInstance`).

- **Jobs.** `vps-act-job@<name>` (or `<name>:<stage>` for `restore.start`) starts
  `vps-job@<name>` without waiting, and the run waits at the busy gate. Run now does nothing
  while the job already waits or runs, and refuses a blocked job. A job with `input = true`
  starts only with a stage that has its `request.json`, once at a time; any other job refuses a
  stage.
  `vps-act-jobstop@<name>` stops only such a job. The other job, test and key actions are
  `vps-act-jobctl@<verb>:<target>`, running as root under one lock, so presses run one by one.
- **Claude.** `vps-act-claude-start` and `-stop` control `vps-claude.service`, which polkit does
  not name and the Services page treats as protected. Start makes it restart always, afresh
  every 7 days (pressed while running, it starts again); 3 failures in 15 minutes leave it
  failed. Stop disables it. See `features/CLAUDE.md` (private).
- **Chrome.** `vps-act-browser@<verb>[:<site>]` runs `vps-act-browser`: start and stop
  `vps-browser.service`, which polkit does not name and the Services page treats as protected, or
  change Chrome's site list, which Chrome reads again at once. See `features/BROWSER.md` (private).

## App groups, versions and keys (2026-11-04)

**Groups.** One manifest with up to six `[member.<name>]` tables is one private pod with a
container per member. At most one member has a hostname and nginx site; the rest have no
address, and a single app can be private too (`access = "private"`). `app.deploy` writes the pod
and members, removes members dropped from the manifest and health-checks each (an `optional`
member that does not answer only gets a note). Other controls take the group or one member.

Members reach each other on loopback by name or up to four unique `aliases`. A member may set
`user` (numeric), `exec` (replaces the command; up to 32 restricted arguments), `tmpfs` (up to 8
writable folders), `volumes_from` (another member's volumes) and `restart = "always"`. A group
may set `low_ports = true` (ports below 1024 without a capability, inside the pod only).

**Removing an app** (root CLI): `vps app rm <app>` keeps data and manifest;
`--purge --confirm <app>` first archives the manifest, key files and data folder (mode 0600),
then deletes them and unused images; if the archive fails, nothing is deleted.

**Change version** (`app.image`), as root: pull the digest from the same repository (a failed
pull, or one over three of the unit's five minutes, changes nothing); pin it in manifest and
unit with automatic updates off and restart; if the health check (or the active state) fails,
restore the old manifest and unit at once.

**Set key** (`app.secret`): the value never appears in a unit name, log or answer.

1. The browser makes a random 16-hex stage id; the Worker signs the body hash. The ticket names
   the key and stage, not the value, whose integrity rests on the agent. It can be set again.
2. The agent writes the value to a new 0600 file in its 0700 stage folder, deletes it if the
   unit does not start, and sweeps unread stages after two hours.
3. Root `vps act secret` opens it without following links, checks it is a small regular file in
   that folder, reads and deletes it, refuses a key the manifest does not list, writes it into
   the root-only key file (0600) and restarts the app if it runs.

**Job keys and test tokens** (`jobs.secret`, `tests.token`) are staged the same way. The agent
and root both require a job's manifest to list the name (`secrets`; never `GH_*`, never the code
tests). The value is encrypted with the host key as one shared credential for every job listing
the name, and replaces any copy a job kept of its own. Only the name, last 4 characters and date
are recorded. Then each job with all its keys, neither paused nor blocked, has its timer
switched on. With job `*`, the agent refuses unless some job lists the name, and root does every
such job, failing if any one fails. Test tokens are kept as the `GH_<NAME>` credential.

## Installing an update (`app.release`, 2026-11-07)

No app uses this today: `RELEASE_APPS` (`contract/releases.ts`) is empty, so the Worker, agent
and root script refuse every target. For a listed app, the build packs its source, the Worker
itself adds the package (up to 1 MiB in base64) after matching version and sum, and root checks
sum, size (8 MiB, 500 text files, plain relative paths), version (newer only), manifest, no
gained or lost address, installed group and not blocked, then builds, switches and puts the old
manifest back if the health check fails (`agent/src/cli/release.ts`). No cf-admin
job may start it ([PERMISSIONS](../security/PERMISSIONS.md#how-a-decision-is-made)).

## Resetting an app (`app.reset`, 2026-11-29)

No group is resettable today: it needs `resettable = true` in the manifest, and a blocked app is
refused. It stops the group, keeps a root-only copy of its folder (newest 3; if the copy fails,
nothing is deleted and the app restarts), empties the folder, gives each `reset_secrets` key a
new value that is never shown, and applies the group again.

## Not in this list

File changes, the terminal and the admin bridge are separate change routes with their own checks
([API-ROUTES](../reference/API-ROUTES.md), [PERMISSIONS](../security/PERMISSIONS.md)).
