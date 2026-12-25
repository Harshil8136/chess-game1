---
title: "Agent Route Table"
status: active
audience: [ai, technical]
last_verified: 2026-12-25
verified_against: [code]
owner: harshil
related_code: [contract/capabilities.ts, contract/bridge.ts, contract/actions.ts, contract/metrics-history.ts, contract/jobs.ts, contract/restore.ts, src/agent/proxy.ts, src/http/router.ts, agent/src/server.ts]
related_docs: [../security/PERMISSIONS.md, ../features/ACTIONS.md, ../features/JOBS.md, ../features/RESTORE-TESTS.md, ../architecture/OVERVIEW.md]
tags: [reference, api, routes, capabilities]
---

# Agent Route Table

> **TL;DR (non-technical):** This is the complete list of things the console can ask the
> server's agent to do, and the permission each one needs. A request for anything not on the
> list is refused before it leaves the private service.

## How to read it

The table is `AGENT_ROUTE_CAPS` in `contract/capabilities.ts`, shared by the Worker, the agent
and the console. The browser calls `/dashboard/vps/app/api/<route>`; the Worker calls the agent
at `/v1/<route>`, signed. A route missing from the table is 404 on both.

- **GET** routes read. **POST** routes (`CHANGE_ROUTES`) change something and carry a signed
  body hash; any other method is 405. The body limit is 16 KiB, except 1 MiB for `files/upload`
  and `restore/stage`, 257 KiB for `apps/bridge`, and 1 MiB plus 16 KiB for `actions/run`
  (it may carry an app's package, `contract/releases.ts`).
- **stream** routes stay open (`STREAM_ROUTES`); every other request is bounded.
- **Wait** is how long the Worker waits for the agent's response headers (`timeoutFor`):
  60 s for slow reads, 15 s otherwise, no limit for streams. A timeout is 504.
- The Worker refuses a missing capability with 403 and `need: <capability>` before it signs
  anything, and the agent checks it again from the signed list.
- The Worker decides on its 30-second copy of the access policy. 18 routes
  (`FRESH_POLICY_ROUTES`) read the stored row first: every change except typing into, resizing
  or closing an open terminal, and the reads a floor guards (the `audit/` routes except
  `audit/alerts`, `logstore/preview`, `browser/state` and `terminal/chrome`). A power taken away
  stops those at once ([PERMISSIONS](../security/PERMISSIONS.md#stored-policy-and-per-person-grants)).
- A fresh sign-in means a cf-admin sign-in from the last 10 minutes, checked by the Worker and
  the agent.
- `ROUTE_TABLE_ID` fingerprints the table. `GET me` returns the Worker's, and the console warns
  when its own differs.

## Host

`apps`, `diagnostics`, `apps/bridge/view` and `actions/job` can also be read by the cf-admin
system jobs that `SYSTEM_JOB_READS` names, and by no other job.

| Route | Type | Capability | Wait | What it answers or refuses |
|---|---|---|---|---|
| `health` | GET | none | 15 s | Liveness; the only unsigned route |
| `system` | GET | `host.view` | 15 s | The server's own facts |
| `metrics/snapshot` | GET | `host.view` | 15 s | Readings now |
| `metrics/stream` | stream | `host.view` | open | Live readings |
| `metrics/history` | GET | `host.view` | 15 s | `range` is `1h`, `24h` (default), `7d` or `30d`, else 400 `bad_range`; at most 720 buckets ([Metrics history](../features/CONSOLE.md#metrics-history)) |
| `services` | GET | `host.view` | 15 s | Services |
| `services/detail` | GET | `host.view` | 15 s | One service |
| `packages` | GET | `host.view` | 60 s | Package and update state |
| `packages/installed` | GET | `host.view` | 60 s | Installed packages |
| `packages/info` | GET | `host.view` | 60 s | One package |
| `processes` | GET | `host.view` | 15 s | Processes |
| `apps` | GET | `host.view` | 15 s | Apps on the platform |
| `timers` | GET | `host.view` | 15 s | Timers |
| `storage` | GET | `host.view` | 15 s | Disks |
| `network` | GET | `host.view` | 15 s | Network |
| `history` | GET | `host.view` | 60 s | Past events |
| `diagnostics` | GET | `host.view` | 15 s | Checks, including the site probes |

## Jobs and code tests

Shapes are in `contract/jobs.ts` and `contract/tests.ts`; behaviour is in
[JOBS](../features/JOBS.md). `jobs/log`, `progress`, `report` and `inside` need `job` and `run`
(400 `bad_run` if either is malformed, 404 for an unknown run).

| Route | Type | Capability | Wait | What it answers or refuses |
|---|---|---|---|---|
| `jobs` | GET | `host.view` | 60 s | The Jobs page: gate, jobs, queue, latest runs (`JobsView`); cached 2 s |
| `jobs/log` | GET | `logs.view` | 60 s | The last 256 KiB of a run's output, with its record |
| `jobs/progress` | GET | `host.view` | 15 s | Record, live steps and usage so far |
| `jobs/report` | GET | `host.view` | 15 s | Record and report; 404 when none, 410 `report_trimmed` once only the digest is kept. Like `progress`, names, counts and timings only |
| `jobs/inside` | GET | `logs.view` | 15 s | Log files, processes and browser tabs of a run (`RunInside`); optional `log` (else 400 `bad_log`) and `tabs=1`; last 64 KiB of a log, at most 16 tab pictures of 200 KiB; secrets masked |
| `jobs/fit` | GET | `host.view` | 15 s | Whether a run with the asked `memory`, `cpus`, `workspace`, `timeout`, `max_wait` would fit (`JobFit`); up to six digits each, else 400 `bad_<name>`; 404 if not installed |
| `jobs/history` | GET | `host.view` | 15 s | Finished runs; optional `job` (400 `bad_job`), `days` 1 to 90 (default 7, clamped); cached 15 s |
| `jobs/digests` | GET | `host.view` | 15 s | The same with each run's digest; `job` required, `days` default 31 |
| `tests` | GET | `host.view` | 15 s | The Code tests page (`TestsView`); GitHub keys by name and last 4 characters only; no parameters |

## Restore tests

| Route | Type | Capability | Wait | What it answers or refuses |
|---|---|---|---|---|
| `restore/info` | GET | `host.view` | 15 s | The `restore_test` job's image, ceilings and lab public key (`RestoreInfo`); 404 if not installed |
| `restore/stage` | POST | `restore.test` | 15 s | One chunk of a staged file; needs a fresh sign-in; refuses a chunk out of order, a bad name, a stage past its cap or one leaving too little disk |

See [RESTORE-TESTS](../features/RESTORE-TESTS.md).

## Logs and files

| Route | Type | Capability | Wait | What it does or refuses |
|---|---|---|---|---|
| `logs` | GET | `logs.view` | 60 s | Logs; login and sudo sources also need `security.view` (agent) |
| `logs/stream` | stream | `logs.view` | open | Follow logs |
| `files/list` | GET | `files.view` | 15 s | A folder |
| `files/read` | GET | `files.view` | 15 s | A file's text |
| `files/download` | GET | `files.download` | 60 s | A file |
| `files/mkdir` | POST | `files.write` | 15 s | New folder |
| `files/upload` | POST | `files.write` | 15 s | Upload |
| `files/rename` | POST | `files.write` | 15 s | Rename |
| `files/delete` | POST | `files.write` | 15 s | Delete; needs a fresh sign-in, and a folder with contents needs its name typed |

## Audit, security and log storage

| Route | Type | Capability | Wait | What it answers |
|---|---|---|---|---|
| `audit/days` | GET | `audit.view` | 60 s | Days on record |
| `audit/events` | GET | `audit.view` | 60 s | The timeline |
| `audit/event` | GET | `audit.view` | 15 s | One event |
| `audit/sessions` | GET | `audit.view` | 60 s | Login sessions |
| `audit/alerts` | GET | `security.view` | 60 s | Alerts |
| `audit/recordings` | GET | `sessions.replay` | 60 s | Terminal recordings |
| `audit/recording` | GET | `sessions.replay` | 60 s | One recording |
| `security/posture` | GET | `security.view` | 60 s | Security posture |
| `security/sessions` | GET | `security.view` | 15 s | Signed-in sessions |
| `security/integrity` | GET | `security.view` | 15 s | Integrity findings |
| `logstore/usage` | GET | `security.view` | 15 s | Log storage used |
| `logstore/preview` | GET | `logs.purge` | 15 s | What a purge would delete |

## The admin bridge

It reaches a private app's admin port without the app having any address (`contract/bridge.ts`). The agent forwards the method,
exact path, query, the Worker's signature headers and the body to the member's `admin_port` on
loopback. The app verifies the Worker's signature itself.

| Route | Type | Capability | Wait | Audited |
|---|---|---|---|---|
| `apps/bridge/view` | GET | `apps.bridge.view` | 60 s | no |
| `apps/bridge` | POST | `apps.bridge.operate`; level `admin` needs `apps.bridge.admin` and a fresh sign-in | 60 s | yes |

- The view query is `app`, an optional `member` and `path`; other parameters are the app's. The
  change body is `{ app, member?, level, path, body? }`, `level` being `operate` or `admin`.
- `path` is lowercase segments of letters, digits, `-` and `_` joined by `/`, at most 128
  characters, with no dots or query. `member` may be omitted when only one has an admin port.
- A system job reads only the exact app, member and path listed in `SYSTEM_JOB_BRIDGE`, which names none today.
- A bad query or body is 400 `bad_request` (`bad_app`, `bad_path`, `bad_level`); a missing level
  capability is 403. The Worker and the agent both check.
- The agent answers 404 `no_bridge`, 502 `bridge_unreachable`, 504 `bridge_timeout` (55 s),
  502 `bridge_too_large` (over 2 MiB) or 502 `bridge_not_json`. Otherwise only the app's status
  and JSON body come back.
- A change the app answers below 400 carries `x-vps-audit: app.bridge app=<group>.<member>
  level=<level> path=<path> status=<status>`, logged with the person's email. Reads are not
  audited, and their log line omits the query, which may hold a person's search words.

## Actions and terminal

The route needs only `host.view`; the request then decides the real capability, in the last
column.

| Route | Type | Capability | Wait | Also needs |
|---|---|---|---|---|
| `actions/run` | POST | `host.view` | 15 s | The action's own capability, and a fresh sign-in where the action is marked `fresh`; reboot also needs Owner or Vendor support and passes an hourly limit ([ACTIONS](../features/ACTIONS.md)). A system job may start only what `SYSTEM_JOB_ACTIONS` lists, with no sign-in |
| `actions/job` | GET | `host.view` | 15 s | An action's progress; `vps-act-*` units only |
| `terminal/open` | POST | `host.view` | 15 s | `terminal.ops` or `terminal.admin` for the account; admin also needs a fresh sign-in, Owner or Vendor support and the hourly limit |
| `terminal/socket` | stream | `host.view` | open | The live WebSocket (`from` is the last sequence received); `terminal.ops` or `terminal.admin`; own session; without `Upgrade: websocket`, 400 at the Worker and 426 at the agent |
| `terminal/stream` | stream | `host.view` | open | Fallback output; same capability (agent); own session |
| `terminal/input` | POST | `host.view` | 15 s | Fallback typing; same capability; own session |
| `terminal/resize` | POST | `host.view` | 15 s | Same |
| `terminal/close` | POST | `host.view` | 15 s | Same |
| `terminal/list` | GET | `host.view` | 15 s | Same capability; only the person's sessions |

## Claude's Chrome

| Route | Type | Capability | Wait | What it answers or refuses |
|---|---|---|---|---|
| `browser/state` | GET | `browser.view` | 15 s | On, starting, off, failed or missing, since when, memory and CPU against their limits, the site list, the newest events (`contract/browser.ts`) |
| `browser/take` | POST | `browser.control` | 15 s | A grant to control Chrome: one use, 30 seconds, for the same person. Owner or Vendor support and a fresh sign-in; audited as `browser.control` |
| `terminal/chrome` | stream | `browser.view` | 30 min | Chrome's screen, a WebSocket carrying VNC. Without `grant` the agent drops every key, pointer move and paste; a used, old or someone else's grant is 403. 429 past 4 screens, 502 `chrome_off` |

The screen's route sits under `terminal/` because the portals in front of this console pass a
WebSocket on there and nowhere else. Chrome itself: `features/BROWSER.md` (private).

## Formats and limits

Message format: `contract/terminal.ts` and
[CONSOLE](../features/CONSOLE.md#how-the-terminal-connects). Fresh sign-in, red lines and hourly
limits: [PERMISSIONS](../security/PERMISSIONS.md).

## Routes served by the Worker itself

Same prefix; these never reach the agent.

| Route | Method | Capability | What it does |
|---|---|---|---|
| `me` | GET | none | Email, role, `caps` (what the console shows), `agentCaps` (what the agent accepts), preview, policy, catalog, signing and agent status, `routes` |
| `releases` | GET | `apps.manage` | App packages built into this Worker (also a system job that may start `app.release`: none today) ([ACTIONS](../features/ACTIONS.md)) |
| `access` | GET | `access.view` | The whole policy |
| `access` | POST | `access.manage` | Save it (compare-and-swap on the revision; up to 64 KiB) |
| `access/person` | GET | `access.view`, or `access.delegate` for a lower-ranked person named in `x-vps-target` | One person's defaults, grant and effective capabilities |
| `access/person` | POST | `access.manage`, or `access.delegate` | Replace or remove one grant (up to 16 KiB; [Delegation](../security/PERMISSIONS.md#delegation)) |
| `access/role` | POST | `access.manage` | Move one capability's default role, keeping other defaults and grants (up to 16 KiB; audit ends `via=role`) |
| `access/catalog` | GET | none (a person) | Every capability, role defaults, and what the caller may delegate |

## Error shapes

Worker errors are `{ ok: false, code, message }`: `bad_actor` (400), `bad_signature` (400,
cf-admin's signature is missing, older than 60 s or wrong), `bad_request` (400), `forbidden`
(403), `not_found` (404), `method_not_allowed` (405), `conflict` (409),
`actor_version_mismatch` (409), `internal` (500), `upstream_error` (502), `not_configured` (503)
and `upstream_timeout` (504). The Worker never answers 401: only cf-admin signs a person out.

The agent answers 401 for an unsigned, stale, replayed or badly signed request. Its own
refusals are `{ ok: false, error, need }`: 403 `forbidden` with `need` a capability,
`fresh_sign_in`, `owner_role`, `own_ticket` or `own_session`; 429 `too_many` with
`need: hourly_limit`; 400 `bad_json` or `bad_ticket` for a body or ticket it cannot use.

## Verification log

| Date | Who | What was checked | Result |
|---|---|---|---|
| 2026-12-25 | claude | The two system job mentions (`SYSTEM_JOB_BRIDGE`, `releases`) after cf-admin's WhatsApp jobs were removed, against `contract/capabilities.ts` | Both lists are empty; nothing else re-checked |
| 2026-12-25 | claude | By script against `contract/capabilities.ts` and `timeoutFor`: every route, method, capability, wait, body limit and the fresh-policy list. By reading: system job lists, proxy checks, error codes. Not checked: each route's parameter limits and cache times, the live server | pass |
