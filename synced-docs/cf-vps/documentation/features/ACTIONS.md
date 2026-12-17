---
title: "Controlled Actions"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-10-16
verified_against: [code]
owner: harshil
related_code: [contract/actions.ts, contract/releases.ts, agent/src/cli/commands.ts, agent/src/cli/release.ts, agent/src/cli/run.ts, scripts/pack-releases.mjs, src/agent/releases.ts, agent/src/collectors/bridge.ts, contract/signing.ts, contract/logstore.ts, contract/jobs.ts, src/agent/proxy.ts, agent/src/server.ts, agent/src/actions.ts, agent/src/limits.ts, host/65-actions, src/ui/components/actions.tsx]
related_docs: [../security/PERMISSIONS.md, LOG-STORAGE.md, JOBS.md, RESTORE-TESTS.md, ../architecture/OVERVIEW.md, ../operations/HOST-MODULES.md]
tags: [feature, actions, polkit, systemd, enforcement]
---

# Controlled Actions

> **TL;DR (non-technical):** The console can change the server in only a handful of fixed
> ways, such as restarting a service, installing updates or rebooting. Each one is a named
> action with its own permission. The request is checked again at every step on its way to
> the server (the console, the private service, the program on the server, the system's own
> permission rule and the root script), and risky ones ask you to type a confirmation word
> first. The riskiest also need a sign-in from the last 10 minutes.

## The actions

Defined once in `contract/actions.ts` (`ACTIONS`). The ids are also the words cf-admin's
activity log uses. **Fresh** means a cf-admin sign-in from the last 10 minutes, checked by the
Worker and again by the agent ([PERMISSIONS](../security/PERMISSIONS.md#fresh-sign-in)).

| Action | Capability | Target | Typed confirmation | Fresh | What it does |
|---|---|---|---|---|---|
| `service.restart` | `services.control` | A service unit | none | no | Restart an allow-listed service |
| `service.start` | `services.control` | A service unit | none | no | Start an allow-listed service |
| `service.stop` | `services.control` | A service unit | the unit name | yes | Stop an allow-listed service |
| `packages.update` | `packages.update` | none | none | no | Refresh package lists (`apt-get update`) |
| `packages.upgrade` | `packages.update` | none | `upgrade` | yes | Install updates; no removals, config files kept |
| `host.reboot` | `host.reboot` | none | `reboot` | yes | Reboot in one minute; cancellable on the host. Owner or Vendor support only, and a few times an hour per person, checked by the agent itself ([PERMISSIONS](../security/PERMISSIONS.md#the-agents-own-red-lines)) |
| `app.deploy` | `apps.deploy` | An app name | none | no | Regenerate the app's unit and site from its manifest, restart, health-check |
| `app.start` | `apps.control` | An app, group or member | none | no | Start the app's container unit |
| `app.stop` | `apps.control` | An app, group or member | its name | no | Stop it; it stays stopped until started again or the server reboots |
| `app.restart` | `apps.control` | An app, group or member | none | no | Restart the app's container unit |
| `app.pause` | `apps.control` | An app, group or member | none | no | Freeze its processes in place (systemd's freezer): memory kept, no CPU, no answers |
| `app.resume` | `apps.control` | An app, group or member | none | no | Unfreeze a paused app |
| `app.block` | `apps.manage` | An app, group or member | its name | no | Stop it and mask its unit, so nothing starts it (a start, a deploy, a reboot or an image update) until it is unblocked |
| `app.unblock` | `apps.manage` | An app, group or member | none | no | Unmask and start it |
| `app.resources` | `apps.manage` | `<app>[.<member>]:<memory>:<cpu %>:<weight>` | none | no | New memory cap, CPU cap (a share of the whole server) and CPU weight; applied live without a restart, and written to the manifest and unit. A group's members take their own; the members together stay within 6G |
| `app.image` | `apps.manage` | `<app>[.<member>]:<64 hex digits>` | `upgrade` | yes | Pin the app or member to an exact version of its image by its sha256 digest, in the same repository. It pulls first and changes nothing if the pull fails or takes too long; then it switches, health-checks, and puts the old manifest and unit back at once if the new version is not healthy. A pinned version never updates on its own |
| `app.secret` | `apps.manage` | `<app>[.<member>]:<KEY>:<stage id>` | none | yes | Write one key the manifest lists in `secrets` into the app's root-only key file, then restart it if it runs. The value is in the request body only (below) |
| `app.release` | `apps.manage` | `<app>:<version>:<sha256>:<stage id>` | none | yes | The Install button: install the newer version of an app this console was built with (only `whatsapp-lab`). Builds its image on the server, applies the group, health-checks the member it built, and applies the old manifest again at once if it is not healthy (below) |
| `app.reset` | `apps.manage` | An app group's name | its name | yes | The Reset button: only a group whose manifest says `resettable = true` (none since the CRM trial ended on 2026-12-05). Stops it, keeps a root-only copy of its folder (the newest 3), empties the folder, gives each member's `reset_secrets` a new value and applies the group again, so it starts empty (below) |
| `logs.purge` | `logs.purge` | Dates and kinds | `delete` | yes | Delete stored log files for past days |
| `logs.vacuum` | `logs.purge` | Days | `delete` | yes | Delete journal files (and recordings in them) older than N days |
| `retention.set` | `retention.manage` | Key and days | none | yes | Change how long one kind of log is kept |
| `job.run` | `jobs.run` | A job name | none | no | Start a server job now; it waits its turn like any run ([JOBS](JOBS.md)) |
| `restore.start` | `restore.test` | `restore_test:<stage>` | `restore` | yes | Start a restore test of the copy staged under `<stage>`, with the resources its request asks for; it waits its turn while the server is busy ([RESTORE-TESTS](RESTORE-TESTS.md)) |
| `restore.cancel` | `restore.test` | `restore_test` | none | no | Stop the restore test waiting or running; its container, work space and staged files are removed |
| `job.stop` | `jobs.run` | A job name | none | no | Stop the run that waits or runs; it is recorded as `cancelled`, never alerted |
| `job.restart` | `jobs.run` | A job name | none | no | Stop the run in flight, then start a new one |
| `job.pause` | `jobs.run` | A job name | none | no | Stop the job's schedule; a run in flight finishes and Run now still works |
| `job.resume` | `jobs.run` | A job name | none | no | Start the job's schedule again |
| `job.block` | `jobs.manage` | A job name | the job name | no | Stop it, mask its run unit and switch its timer off, so nothing starts it until it is unblocked |
| `job.unblock` | `jobs.manage` | A job name | none | no | Unmask it; its timer starts again unless it is paused |
| `job.limits` | `jobs.manage` | `<job>:<memory>:<cpus>:<timeout>:<max_wait>:<retry>` or `<job>:reset` | none | no | Limits for its next run, kept as an override beside the repository's manifest |
| `job.schedule` | `jobs.manage` | `<job>:<pattern>` or `<job>:repo` | none | no | A schedule from the fixed patterns (never more often than every 5 minutes), kept as a timer drop-in |
| `tests.token` | `jobs.manage` | `<NAME>:<stage id>` | none | yes | Keep a GitHub token for the code tests, encrypted with the host key as the job's credential `GH_<NAME>`; write-only like `app.secret` (the value is in the request body only, and must be a GitHub token); only the name and last 4 characters are kept |
| `jobs.secret` | `jobs.manage` | `<job>:<NAME>:<stage id>`, or `*:<NAME>:<stage id>` for every job that lists `<NAME>` | none | yes | Keep a key for a server job (an Oltrem API key, a Claude Code token), encrypted with the host key as the one shared credential `jobs-shared.<NAME>` that every job whose manifest lists `<NAME>` uses, now and when installed later (set once, 2026-12-12; a job's own older `job-<job>.<NAME>` stays valid and wins); `<NAME>` must be one the job's manifest lists in `secrets` (never `GH_*`, and never the code tests, which keep `tests.token`); write-only like `tests.token` (the value, 8 to 4096 printable characters with no space, is in the request body only); only the name and last 4 characters are kept. Then the timer of every job whose keys all exist (its own or shared) and that is neither paused nor blocked is switched on |
| `tests.untoken` | `jobs.manage` | `<NAME>` | the name | no | Delete a code tests GitHub token |
| `tests.plan` | `jobs.manage` | `[once_]<repos>_<kinds>`: repositories `none` or ids joined by `:`, kinds `all` or kind ids joined by `:` (`parseChoiceTarget`, `contract/tests.ts`); the older `none` or `<ids>` means every kind | none | no | Which catalog repositories and kinds of test the code tests test: the nightly choice (`plan.json`), or with `once_` only the next run started from the console within 60 minutes (`next.json`) |
| `claude.start` | `terminal.admin` | none | none | yes | Start Claude on the server as `vps-admin` and keep it on: enabled, so back after a reboot or a crash, and restarted fresh every 7 days (pressed while it runs, it starts again fresh); Owner or Vendor support only, and counted with the admin terminal's hourly limit (private: `features/CLAUDE.md`) |
| `claude.stop` | `terminal.admin` | none | none | no | Stop Claude on the server now and keep it off (disabled), reboots included, until Start; never held back by the hourly limit |

Target shapes (checked by `checkActionRequest`): a unit is `[A-Za-z0-9@._:-]` ending in
`.service`, at most 120 characters; an app is lowercase letters, digits and hyphens; a job is
lowercase letters, digits and underscores (`JOB_NAME`, no hyphen, so no unit escaping);
`restore.start` is `restore_test:` and 16 lowercase hex characters (`parseRestoreTarget`,
`STAGE_ID`), and `restore.cancel` is exactly `restore_test`;
`job.limits` is checked by `parseJobLimits` against the manifest's own bounds (memory 16M to 3G,
up to 4 cores, time 10s to 4h, wait 30s to 4h, retries 0 to 2) and `job.schedule` by
`parseScheduleTarget` (every 5, 10, 15, 20 or 30 minutes; hourly at a minute; every 2, 3, 4, 6, 8
or 12 hours at a minute; daily or weekly at a time, UTC);
the app controls take an app, a group, or a member as `<group>.<member>` (`APP_REF`), and
`app.deploy` an app or a group only (a member deploys with its group), and `app.reset` an app name
(the root script refuses anything but a group whose manifest says `resettable = true`);
`app.resources` is `<app>[.<member>]:<memory>:<cpu %>:<weight>` (`parseAppResources`: memory 32M to 6G,
CPU cap 5 to 100 percent of the whole server where 100 is no cap, weight 1 to 10000);
`app.image` is the ref and 64 lowercase hex digits (`parseAppImageTarget`); `app.secret` is the
ref, a key name of capitals, digits and underscores (at most 64, never `DATABASE_URL`, which
`vps db create` owns) and a 16-hex stage id (`parseAppSecretTarget`), and its body carries
`value`, one line of 1 to 8192 characters (`isSecretValue`); `app.release` is an app in
`RELEASE_APPS`, an `x.y.z` version, the package's 64-hex sha256 and a 16-hex stage id
(`parseAppReleaseTarget`, `contract/releases.ts`), and its `value` is the package in base64, up
to 1 MiB (`isReleaseValue`), which the Worker adds itself; any other action refuses a value;
`logs.purge` is `YYYYMMDD:YYYYMMDD:kind.kind` (real dates, from before to, never today, at
most 400 days, known kinds without repeats); `logs.vacuum` is 1 to 3650 days; `retention.set`
is `<key>:<days>` within that key's limits. An action that takes no target refuses one.
Errors: `unknown_action`, `bad_target`, `protected`, `confirm_required`, `includes_today`,
`range_too_long`, `out_of_range`, `bad_value`; from the agent also `bad_json` (a body that is not JSON),
`bad_ticket` (no action ticket for exactly this unit) and 502 `action_refused` (the unit did not
start). Refusals carry `need`: the capability, `fresh_sign_in`, or from
the agent `owner_role` (403) and `hourly_limit` (429), each with a plain-words `message` that the
console shows beside the button.

Protected units are refused whatever the allow-list says: SSH, auditd, Vector, the agent,
the terminal signer, the tunnel connector, dbus, polkit, `systemd-*`, user and getty
instances, and the action units themselves (`isProtectedUnit`).

## Enforcement chain

| # | Where | What it checks |
|---|---|---|
| 1 | Console | Hides or disables the button without the capability; asks for the typed word |
| 2 | Worker (`proxyToAgent`) | The route needs `host.view`; `checkActionRequest` validates the action, target and confirmation; the action's own capability is in the person's list; fresh sign-in where required. Then it adds the action ticket for exactly this unit (below) to the body and signs the body hash, so the agent runs exactly this body, and the actor with the person's role and sign-in time |
| 3 | Agent (`actions/run`) | Verifies the signature and nonce, repeats `checkActionRequest` and the capability check, then its own checks from the signed actor: a reboot only for the owner or vendor support role, the fresh sign-in where required (refused when the time is missing, old, or more than a minute ahead), and the hourly limit on reboots. It refuses a ticket that names another unit (`bad_ticket`). Then it starts the unit with `systemctl start --no-block` as its own unprivileged user. The job id is the systemd invocation id |
| 4 | polkit rule | Lets only the agent user start units named `vps-act-*` (fixed oneshot units, and templated ones with a restricted instance name). Any other verb, unit or polkit action is denied |
| 5 | Root oneshot unit | First `vps-act-ticket.mjs` checks the Worker's ticket (below), then a fixed script that validates its target once more. `vps-act-svc` allows a unit only if it is an app unit created by the platform or is listed in a root-owned allow-list file, and never if it is protected. The app controls run `vps act <verb>:<target>` from `vps-act-app@.service`, which accepts only the app verbs (`APP_VERBS`), a valid app, group or member, resources within the bounds, a digest, or a key the manifest lists, and refuses to start, restart, pause or deploy a blocked app |

A caller who skips the console still meets checks 2 to 5. A caller who skips the Worker still
meets 3 to 5, because the agent trusts only what the Worker signed: the capability list, and the
role and sign-in time in the actor. A caller who skips the agent still meets 5: no unit runs
without the Worker's ticket.

## Action tickets (the host trusts the Worker, not the agent)

polkit lets the agent account start every action unit, so the units do not trust the agent.
For each console action the Worker signs a ticket (`contract/action-ticket.ts`): it is valid for
60 seconds, can be used once, and names the exact unit, the person and the request. The agent
writes it to its own runtime folder and starts the unit. Every action unit runs
`vps-act-ticket.mjs` as root first (`ExecStartPre`), which checks the following:

- the signature, against the Worker's production key only (never the laptop dev key);
- the unit, which must match the ticket;
- the time;
- the nonce.

When the ticket passes, it logs who asked. Otherwise it stops the unit before anything runs.
The server holds no signing key, so even a compromised agent cannot delete logs, change
retention, reboot, upgrade or touch services by itself. The module's live test proves both
refusals: an action with no ticket, and an action with a ticket signed by another key.

## Jobs and the audit trail

- `actions/run` returns `{ unit, job }`. `actions/job` with that pair returns the job's state
  (`running`, `succeeded`, `failed`, `superseded`, `unknown`), its exit status and the unit's
  journal lines for that invocation. Only `vps-act-*` units can be read.
- The agent logs every request to the journal with the person's email, and sets an
  `x-vps-audit` response header: the action id, `target=` and `job=` tokens. The Worker passes
  that header through, and cf-admin turns it into an activity-log row.
- Purge and retention scripts also write journal lines that Vector classes as `security`
  and raises as a `log_purge` alert; see [AUDIT-PIPELINE](../security/AUDIT-PIPELINE.md).

## Host side (`65-actions`)

The module installs the root scripts, the oneshot units (`vps-act-<verb>` and templated
`vps-act-<verb>@` forms), the service allow-list and the polkit rule. `vps-act-job` is the
one script that starts something and does not wait for it: it checks the job exists, marks the
run as a person's, and starts `vps-job@<name>.service` with `--no-block` (the run then waits on
the busy gate, [JOBS](JOBS.md)); a Run now while that job already waits or runs starts nothing
new. Its instance is either `<name>` (Run now) or `<name>:<stage>` (`restore.start`): a job
whose manifest says `input = true` starts only the second way, only when the stage exists with
its `request.json`, and a second start while it waits or runs is refused. `vps-act-jobstop@<name>`
(`restore.cancel`) stops the job's unit, and only for a job that takes input; like every console stop it
leaves the cancel mark, so the run ends `cancelled` and raises no alert. Run now refuses a blocked
job, with the way out. The other job controls share one template,
`vps-act-jobctl@<verb>:<target>`, which runs `vps job act` as root under one lock
(`flock /run/lock/vps-jobctl.lock`), so two people's presses are served one after the other;
its lines sit with the job runner's in the journal. `vps-act-claude-start` and
`vps-act-claude-stop` run `vps-act-claude start|stop`, which start and stop the one long-running
unit the module installs, `vps-claude.service` (installed with 24 hours and no restart; since
2026-12-05 Start writes its drop-in `always-on.conf`, `Restart=always` and a fresh restart after
7 days, and enables it, and Stop removes both; tried 3 times in 15 minutes before it is
left failed; its `ExecStartPost`, `vps-claude-settle`, fails a start whose Claude ended at once);
polkit names the two action units, never that unit, and the Services page treats it as
protected. `tests.token`, `tests.untoken`, `tests.plan` and `jobs.secret` are `vps-act-jobctl@` verbs
(`vps job act token|untoken|plan|secret`); a token is staged like a key (below), in
`/var/lib/vps/jobs-stage/tests_token/<stage>` (a job's key, `jobs.secret`, in `.../job_secret/<stage>`). Its `test` step runs
the scripts on scratch trees. A unit-template test (`test/host-units.test.ts`) checks that
every templated unit passes the unescaped instance (`%I`) to its script, because the Worker
escapes unit names the way `systemd-escape` does (`escapeUnitInstance`).

## App groups, versions and keys (2026-11-04)

An **app group** is one manifest with up to six `[member.<name>]` tables: one private pod
(`app-<group>.service`) with a container per member (`app-<group>.<member>.service`). Members
reach each other on the pod's own loopback; at most one member has a hostname and an nginx
site, and the rest have no address. `app.deploy` on the group writes the pod and every member,
removes a member taken out of the manifest, and checks each member's health; a member marked
`optional` only gets a note when it does not answer, and `vps doctor` shows it stopped or
blocked without counting it as a problem. Every other
app control takes the group (the pod, which starts and stops its members with it) or one
member. A single app can be private too (`access = "private"`): no site, only its loopback port.

Inside the pod, every member is reachable by its own name, and by up to four `aliases`: each goes
into the pod's one `/etc/hosts` as its localhost, so members call each other as they did on a
compose network (`http://waha:3000`, Redis as `evolution-redis`). Two members may not share a name
or an alias. A member may also name `user` (a numeric `uid` or `uid:gid`, for an image whose
entrypoint would need root powers the pod does not give, such as Redis's) and `exec` (up to 32
arguments that replace the image's command, like `["--appendonly", "yes"]`; each argument is
letters, digits and `._/:=@+,-` only, so systemd has nothing to split or expand). Added
2026-11-04 so the hotel's current WhatsApp stack moves in with no change to its workflows.

Since 2026-11-29 (added for the CRM trial, which ended 2026-12-05) a member may also name `tmpfs` (up to eight
absolute folders, each a small writable tmpfs, for an image that writes its run files under a
read-only root, like Apache's `/run/apache2`) and `volumes_from` (another member of the group
whose volumes it mounts at the same paths, for a worker or cron beside its app). A group may set
`low_ports = true`, which lets its members listen on ports below 1024 without a capability (the
pod's own `net.ipv4.ip_unprivileged_port_start=0`, inside its network namespace only). A member may set `restart = "always"` (default `"on-failure"`) when its program exits 0 while it waits for another member, as a background worker may while its app installs itself.

`vps app rm <app>` keeps the app's data and manifest. `vps app rm <app> --purge --confirm <app>`
(the CLI only, as root) first packs the manifest, its key files and `/srv/apps/<app>/` into
`/srv/backups/apps/<app>-<time>.tar.gz` (0600), and only then deletes them and the images no
other manifest names; when the archive fails, nothing is deleted.

**Change version** (`app.image`) runs as root in `vps-act-app@image:<ref>:<digest>`:

1. Pull `<repository>@sha256:<digest>`. A failed pull changes nothing. A pull that used more
   than three of the unit's five minutes stops here too, so the switch always has time to
   finish.
2. Write the manifest and the unit with the pinned image (and no automatic image updates), then
   reload systemd and restart.
3. Wait for the health check, or for the unit to be active when there is none. If it fails, put
   the previous manifest and unit back and restart: the app runs its old version again.

**Set key** (`app.secret`): the key's value never touches a unit name, a log line or an answer.

1. The console makes a random 16-hex stage id in the browser and sends the key name and stage in
   the target, and the value in the body. The Worker checks both and signs the body hash; the
   ticket binds the unit, which names the key and stage but not the value.
2. The agent writes the value to `/var/lib/vps/jobs-stage/app_secret/<stage>` (created new, never
   over a file, 0600, in its 0700 folder) and starts the unit. If the unit does not start, the
   agent deletes the stage. A stage nobody read is swept after two hours like a job's.
3. Root `vps act secret` opens the stage without following links, checks it is a small regular
   file in that exact folder, reads it and deletes it whatever happens next. It refuses a key the
   manifest does not list, then writes `KEY=value` into the root-only key file (0600:
   `/etc/vps/apps/<app>.env`, or `<group>.<member>.env` for a member) and restarts the app if it
   runs.

The ticket proves who asked for which key, not the value itself: the value's integrity rests
on the agent, as a file upload's does. The person can always set the key again.

**Set key for a server job** (`jobs.secret`, 2026-12-11) has the same shape as `tests.token`: the
target is `<job>:<NAME>:<stage id>`, the value is in the body, and the agent stages it in
`/var/lib/vps/jobs-stage/job_secret/<stage>` only after checking that the job's manifest
(`secrets = [...]`) lists `<NAME>`. Root `vps job secret` reads the stage once and deletes it,
checks the manifest again, encrypts the value with `systemd-creds` as the shared
`/etc/credstore.encrypted/jobs-shared.<NAME>` (since 2026-12-12 a key is set once, never per job;
`vps-job@` imports `jobs-shared.*` and the runner hands a job a shared key only when its manifest
lists the name, a job's own `job-<job>.<NAME>` winning) and writes only the name, the last 4
characters and the date into `/etc/vps/jobs/keys/_shared.json`. Every job whose keys now all
exist (own or shared) and that is neither paused nor blocked has its timer switched on
(what `66-jobs enable` does); `vps job share-keys`, run once as root, turns the keys already stored per job into shared ones (what `66-jobs enable`
does for one job) and says so in its result line; otherwise the timer stays off and the line
names what is missing.

With the job part `*` (`*:<NAME>:<stage id>`, the Jobs page's default when another job lists the
same name) one paste goes to every job whose manifest lists `<NAME>`. The agent accepts `*` only if
at least one valid manifest lists the name (else `bad_target`, before anything is staged). Root
reads the stage once and deletes it (also on a refusal), checks the value, then for each such job
in name order encrypts, updates its keys file and applies the same enable rule, printing one line
per job (last 4 only). It exits 0 if every job succeeded and 1 if any encryption or timer start
failed; the code tests are never included. The action id is unchanged, so the audit verb is too.

## Installing an update (`app.release`, 2026-11-07)

The owner asked for lab updates without uploads or commands. The source of every app the
console can install sits in this repository (`RELEASE_APPS` in `contract/releases.ts`: only
`whatsapp-lab`, so the live bot's group is never changed by a button), so each Worker build
carries it:

1. **The build packs it.** `npm run build` runs `scripts/pack-releases.mjs` first: each app's
   folder becomes one package, base64 of gzip of `{ app, version, files }` (every file as text,
   in a fixed order), written to `public/_releases/<app>-<version>.b64` with an `index.json` of
   `{ app, version, sha256, chars }`. Vite copies them into the Worker's assets at
   `/_releases/`, outside the console's path, so outside requests get 404 and only the Worker
   reads them.
2. **The Apps page offers it.** `GET releases` (the Worker answers it from its assets, for
   `apps.manage`) lists the packages. When one is newer than the version in the member's image
   tag (`localhost/whatsapp-lab-phone:<version>`), an **Updates** panel shows "Install
   `<version>`". The first install of an app is still by hand.
3. **The Worker adds the package.** The button sends only the target, with a new random stage id.
   The Worker reads its own index and package, checks the version and sum match the target and
   the length matches the index, and puts the package in the body as `value`, whatever the
   browser sent; a page from before a deploy gets "Reload the page". Then the usual checks and
   ticket: the ticket binds the unit, which names the version and the sum.
4. **The agent stages it** like a key: `/var/lib/vps/jobs-stage/app_release/<stage>`, created
   new, 0600, deleted if the unit does not start, swept after two hours.
5. **Root installs it** in `vps-act-app@release:<app>:<version>:<sha256>:<stage>` (`vps act
   release`, `agent/src/cli/commands.ts` and `release.ts`). It reads the stage once and deletes
   it, then checks before changing anything: the sum is the one the ticket names; the package
   unpacks to at most 8 MiB and 500 files with plain relative paths (no `..`, no leading dot or
   slash) and text only; `package.json` names the version; `<app>.toml` is the group with the
   member on `localhost/<image>:<version>`; no member gains or loses an address. It refuses a
   version that is not newer than the one running (the same one is "already runs"), an app not
   installed as a group yet, and a blocked app.
6. It writes the package to `/srv/apps/<app>/src.next/`, builds the image in the tools slice
   (`podman build -t localhost/<image>:<version>`, 1 GB memory cap; a failed build switches
   nothing), writes the new manifest with the group's loopback ports kept, and applies the group.
7. When the member it built answers its health check, `src.next` replaces `src`. When it does
   not, the previous manifest is written back and applied, so the old version runs again, and
   `src` is left as it was.
8. Once the version runs and is healthy (or was already running), the failed marks of the same
   app's earlier install runs are cleared (`systemctl reset-failed` on exactly those
   `vps-act-app@release:<app>:…` units), so Services and Needs attention do not keep a red the
   app no longer has. Their logs stay in the journal. Nothing is cleared after a rollback.

The whole run is the job the button opens, recorded in cf-admin's activity log as
`vps_app_deploy`. Installing needs the agent from 2026-11-07 or later; an older agent refuses
the action as unknown.

`vps` gives a program it runs no input unless it has some to give, and a program that exits
before reading its input is not an error (`agent/src/cli/run.ts`). The first agent with the
button lacked this: a fast helper that finished first made `vps` stop with `write EPIPE`, so an
install that had worked showed as failed, or one stopped at its first step
([incident 2026-11-07](../records/incidents/2026-11-07-install-button-epipe.md)). A failed
Install before the build has changed nothing and can simply be pressed again.

### Installing by themselves (cf-admin's `lab-update` job, 2026-11-07)

The owner chose that lab updates install with no press. cf-admin's `lab-update` job does what
the button does, as its own system actor (`x-vps-actor` with `kind: 'system'`, signed by
cf-admin), on the five-minute tick: it reads `releases`, reads `apps` for the version the
member runs, and starts `app.release` for a newer package, once per package; then it reads the
run's result with `actions/job` and records it. The server allows that job exactly this
(`SYSTEM_JOB_READS` and `SYSTEM_JOB_ACTIONS` in `contract/capabilities.ts`):

- **Its reads** are `apps` and `actions/job`, signed with `host.view`, and `releases`.
- **Its one action** is `app.release`. On `actions/run` it holds `host.view` and
  `apps.manage`, and the Worker and the agent both refuse it every other action, including the
  other `apps.manage` ones. Every other job starts nothing.
- **No sign-in is asked for**, since no person presses it; `app.release` stays `fresh` for a
  person. The agent skips the check only when the signed role is `system` and the signed name
  is a job `SYSTEM_JOB_ACTIONS` lists for the action. Needs the agent from the same day.
- **The ticket** names the job as `lab-update@system` (the root check wants an address), with
  cf-admin's request id, so the journal says which job asked.
- Everything else is the button's path: the Worker's own package, the root unit's checks
  (never an older version), the health check and the rollback. `RELEASE_APPS` is the lab only.

## Resetting an app (`app.reset`, 2026-11-29)

Built for the CRM trial (ended 2026-12-05; no group is resettable now): one press starts an app
group again as on its first day. `vps act reset:<group>` (and `vps app reset <group>
--confirm <group>` in the terminal) refuses any app whose manifest does not say
`resettable = true` and a blocked app. Then it stops the group, copies `/srv/apps/<group>/` to
`/srv/backups/apps/<group>-reset-<time>.tar.gz` (root only; only the newest 3 reset copies of
that app are kept, and nothing is deleted when the copy fails, the app is started again
instead), empties the folder, writes a new random value for each key a member lists in
`reset_secrets` (one value per key name, so members that list the same key keep sharing it; the other keys stay, so the databases come back with the same passwords), and
applies the group: the folders are made again, the databases start empty and the app installs
itself. The manifest, the images, the site, the tunnel route and the Access app stay. The new
values are never shown; they are read on the server from the app's root-only key files. The plan:
[specs/2026-11-29-crm-reset-and-people.md](../specs/2026-11-29-crm-reset-and-people.md).

## Not in this list

File changes (`files.write`), the terminal (`terminal.ops`, `terminal.admin`) and the admin
bridge to a private app (`apps.bridge.*`) are separate change routes with their own checks; see [API-ROUTES](../reference/API-ROUTES.md) and
[PERMISSIONS](../security/PERMISSIONS.md).
