---
title: "Server Console Pages"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-26
verified_against: [code]
owner: harshil
related_code: [src/ui/pages.ts, src/ui/home-view.ts, src/ui/work-view.ts, src/ui/needs.ts, src/ui/screens, src/ui/shell, src/ui/App.tsx, src/ui/hooks.ts, src/ui/api.ts, src/ui/me.ts, src/ui/terminal-link.ts, src/http/router.ts, contract/metrics-history.ts, agent/src/recorder.ts]
related_docs: [../security/PERMISSIONS.md, ACTIONS.md, JOBS.md, CODE-TESTS.md, RESTORE-TESTS.md, LOG-STORAGE.md, ../reference/API-ROUTES.md]
tags: [feature, console, ui, pages]
---

# Server Console Pages

> **TL;DR (non-technical):** The Server page in the admin portal is a console with six places:
> Home, Code tests, Work, Server, Logs and files, Access and terminal. Home says in one line
> whether anything needs you. Each person sees only the pages their permissions allow, and every
> page keeps the address it always had.

## The six places

Twenty-five pages in six places (`PLACES` and `PAGES` in `src/ui/pages.ts`). The capability opens
the page; the Worker and the agent enforce it again on every call. A page's id is its address,
`/dashboard/vps/<id>`, and never changes, so old links and bookmarks keep working. **All pages**
(the four squares) opens any page and knows its old name.

| Place | Page | Was, before 2026-12-25 | Id | Needs | Answers |
|---|---|---|---|---|---|
| Home | Home | Overview | `overview` | `host.view` | Does anything need me? |
| Code tests | Code tests | the same | `code-tests` | `host.view` | How are my repositories holding up? |
| Work | Jobs | the same | `jobs` | `host.view` | Did the jobs run, and what runs next? |
| Work | Sales | new; was a file in the job's run | `sales` | `host.view` | Which companies do I contact today? |
| Work | Restore tests | the same | `restore` | `host.view` | Do the backups restore? |
| Server | All | new; the Overview's figures | `server` | `host.view` | How is the server, at a glance? |
| Server | Usage | Metrics, and the Overview's live charts | `metrics` | `host.view` | How busy is it, now and over 30 days? |
| Server | Apps | the same | `apps` | `host.view` | Are the apps healthy? |
| Server | Services | the same | `services` | `host.view` | What has failed, and what runs? |
| Server | Timers | the same | `timers` | `host.view` | What starts by itself, and when? |
| Server | Processes | the same | `processes` | `host.view` | What is using the machine? |
| Server | Updates | Packages | `packages` | `host.view` | Are updates or a reboot waiting? |
| Server | Disks | Storage | `storage` | `host.view` | Is any disk filling? |
| Server | Network | the same | `network` | `host.view` | Is the tunnel up, and what listens? |
| Server | Security checks | Posture | `posture` | `security.view` | Is the server hardened? |
| Server | Health checks | Diagnostics | `diagnostics` | `host.view` | Is the plumbing healthy? |
| Logs and files | Logs | the same | `logs` | `logs.view` | What did the journal say? |
| Logs and files | Activity | Timeline | `timeline` | `audit.view` | Who did what? |
| Logs and files | Alerts | the same | `alerts` | `security.view` | What was flagged? |
| Logs and files | Files | the same | `files` | `files.view` | Browse and change files |
| Logs and files | Log storage | the same | `logstore` | `security.view` | How much room do logs take? |
| Access and terminal | Terminal | the same | `terminal` | `terminal.ops` | A recorded shell |
| Access and terminal | Chrome | (new, 2026-12-25) | `chrome` | `browser.view` | What is Claude's Chrome doing? |
| Access and terminal | Recordings | the same | `recordings` | `sessions.replay` | Replay a session |
| Access and terminal | People | Access | `access` | `access.view` | Who may do what? |
| Access and terminal | API | the same | `api` | `api.raw` | Raw read-only JSON |

The same console opens in the owner's Oltrem portal, without the People page: there the portal decides
who may open it ([the second console](../operations/DEPLOY.md#the-second-console)).

## How the console behaves

- **The frame.** It runs inside the portal's Server page and copies its light or dark theme. There is
  one menu row: a computer shows the six places in it, the open one with its pages beside its name; a
  phone shows the pages of the place, and the six places at the bottom. Server's pages fold into
  Running, Room and Safety, each with a lamp when something in it waits or is broken. The look is the design system
  (`documentation/reference/DESIGN-SYSTEM.md`, private).
- **Every page opens with its answer**, then the work, then an About sheet that explains it. What a
  page says is a pure function in `src/ui/<page>-view.ts`, tested without a browser.
- **Find** (the magnifier, `/`, Ctrl or Cmd and K) searches pages, services, jobs, apps and actions. An
  action always asks first.
- **A service, job or app opens at the side:** its state and why, the one action that fits, its ties and
  its last lines.
- **Only what a person may use.** `GET /api/me` returns their capabilities. A page or place without
  its capability is not listed; a button without it is disabled and says why.
- **What needs you** comes from failed services, a waiting reboot, security updates (with their
  names), code test findings, failing or blocked jobs, blocked apps and companies waiting in sales.
  What is broken comes first. It is read on opening and every 10 minutes while the tab is visible.
  What is not known yet, or may not be seen, is left out, never guessed.
- **Live data stops while the tab is hidden** and starts again on return, with the last five minutes
  read once more. A dropped stream is retried after 2 seconds, doubling to 30. The Logs live tail and
  the Terminal stay connected.
- **Pages load on first visit;** only Home is in the first script.
- **A console newer than its Worker** says so (the route-table fingerprint differs).
- After each navigation the console posts `{ type: 'cf-vps:route', v: 1, path, label }` to the portal,
  so the address bar and the tab title follow.
- Nothing empty takes room: a list with nothing to show says so in one row.

## The pages

**Home.** One sentence: what is wrong, then what runs now. The last 24 hours on one line: the
processor, under it each run as long as it took, and the alerts at their moment; what came after the
last visit in this browser is tinted. What needs you, each with its button; what is new since that
visit; the four figures now; and the day against the day before. When something could not be read it
says so.

**Code tests.** See [CODE-TESTS](CODE-TESTS.md).

**Jobs** ([JOBS](JOBS.md)). What failed, is blocked or is paused; the last 7 days as a grid of jobs
by days, where a press opens that day's run; and what runs next. Then what runs or waits now, a card
per job with its controls, the history with its charts, and "Could a job start now?". Run now, Stop,
Restart, Pause and Resume need `jobs.run`; Block, Unblock, limits and schedule need `jobs.manage`;
output needs `logs.view`. A job that lists `secrets` (today the `sales` job, with one key) has a
**Keys** section: a key is written once, never shown again, and kept for every job that needs it.
`?job=<name>` filters the history; `?run=<job>/<run>` opens a run.

**Sales** (private: `features/SALES-BOT.md`). The companies of the last run, each with why, the message and
its form, number or map; how many wait in Oltrem against the mark where research holds; the week's
contacts, replies and meetings; and the run's notes. A dry run, a blocked job or a report that cannot
be read is said plainly.

**Restore tests** ([RESTORE-TESTS](RESTORE-TESTS.md)). The running test's steps, or the last result; the
score of the last 12 tests as a line; past tests, each opening its report; and the test lab. Cancel
needs `restore.test`. Tests are started from the backup console.

**Server, All.** The machine: the ways in, and its processor, memory and disk as squares in the colour
of who holds them. Who holds the disk is not measured, so
it is one colour. Then each page of the place with its one figure.

**Usage** ([Metrics history](#metrics-history)). CPU and memory, disk and network live over five
minutes; then seven recorded charts over 1 hour, 24 hours, 7 or 30 days. About holds the host facts.

**Apps.** Every app with its state, memory, CPU and restarts, those with issues first; a group folds
its members. A row opens its inspector: limits, version, keys, reset. Start, Restart, Pause, Resume and
Stop need `apps.control`; Block, limits, keys, version and reset need `apps.manage`; Deploy needs
`apps.deploy`. What each does: [ACTIONS](ACTIONS.md). A new version the console was built with shows as
an Updates panel (none today).

**Services.** Every unit by state, failed ones first. Restart, Start and Stop need `services.control`,
Stop also a sign-in from the last 10 minutes; protected units show none.

**Timers.** Which runs next, the next 24 hours on one line (ours in green, the system's own in grey),
and every timer with its next and last run.

**Processes.** What uses CPU and memory most, then every process with filters, a tree and a pause.

**Updates.** Security updates first, then the others and every installed package. Refresh and Upgrade
need `packages.update`, Upgrade also a recent sign-in.

**Disks.** Every mount, amber from 80% and red from 90% of its space or inodes.

**Network.** The tunnel, the interfaces and every listening port. A port that listens beyond loopback
is a warning: the console cannot see the cloud firewall that decides whether it is reachable.

**Security checks.** Scored checks with their evidence in four tabs: Baseline, Integrity (with the
files changed each day), Accounts and Exposure.

**Health checks.** Agent, signing, tunnel, clock, audit pipeline and outside checks, failures first.
Reboot sits at the end: it needs `host.reboot`, a recent sign-in, and an update that waits for it.

**Logs.** The journal by words, unit, priority and time, or live; bars show which units wrote the
lines in view, and a press keeps one. Login and sudo sources need `security.view`.

**Activity.** One day's audit events; bars show how many of each kind, and a press keeps one. SSH
sessions are behind a button.

**Alerts.** Seven days as bars, a press opens a day; then its alerts, newest first. Each is also in
Activity.

**Files.** Preview, find and download (`files.download`); create, upload, rename and delete
(`files.write`, delete also a recent sign-in) inside app source and config folders and the share
folder only. Secrets are refused. Downloads stop at 200 MB.

**Log storage.** See [LOG-STORAGE](LOG-STORAGE.md).

**Terminal.** One recorded session at a time, two open per person and four in all; it ends after 10
minutes without typing or 30 in all. The sudo account needs `terminal.admin` and a sign-in from the
last 10 minutes ([hourly limits](../security/PERMISSIONS.md#hourly-limits)). Copy all takes the newest
2,000 rows; a phone gets a key row and full screen. While no session is open, holders of
`terminal.admin` see Claude on the server (on, off, hours left), and holders of `sessions.replay` the
last recorded sessions.

**Chrome.** The live screen of the sealed Chrome Claude uses on the server, with its start and stop, the
sites it may open, what it uses and who did what. Only an Owner or Vendor support sees it. Opening the
page only watches; **Take control** hands over the mouse and keyboard after a recent sign-in, with a typing
field and a key row on a phone. Until Chrome is installed the page says so. The picture is drawn by noVNC, a
library this one page loads when it is opened. The rules: `features/BROWSER.md` (private).

**Recordings.** Sessions of up to 90 days, replayed with speed, skip and export.

**People.** Each role's permissions as dots, personal grants with their end dates, and what every
capability unlocks. Editing needs `access.manage`. The rules: [PERMISSIONS](../security/PERMISSIONS.md).

**API.** Any read route, with its JSON.

## How the terminal connects

A session has one live connection: a WebSocket from the page, through cf-admin's gateway and
this Worker, to the agent (`GET /api/terminal/socket`, upgraded). The output, each keystroke
and window size travel on it as small messages, so typing does not wait for a request through
two Workers. The message format is in `contract/terminal.ts`: output is binary, a 4-byte
sequence number and the bytes; typing is binary; a window size is the text
`{"t":"resize","cols":…,"rows":…}`; the end of the session is the text `{"t":"end","reason":…}`.
The Worker checks the capability, signs the request, and hands back the agent's socket
untouched, so it spends no CPU per message.

If the socket cannot open at all (an agent from before 2026-10-16, or a network path that
refuses upgrades), the page uses the older way for the rest of its life: the output as
server-sent events (`terminal/stream`), typing and window sizes as POSTs. Typing then goes one
request at a time, in order, so nothing typed is reordered. Either way a dropped connection
reconnects by itself after 1, 2 and then every 5 seconds, resuming from the last output
received, and gives up after 12 failures (about a minute). The session itself stays on the
server until its own limits end it, and Open sessions lists it to reattach. The rules are in
`src/ui/terminal-link.ts`.

**Typing shows at once.** When the server's echo takes longer than 30 ms, what is typed is
drawn over the terminal at the cursor straight away, and the server's echo replaces it
(`src/ui/terminal-predict.ts`, the way mosh predicts its echo). Nothing is written into the
terminal, so a wrong guess just disappears. A guess is shown on a line only after the server
has echoed a typed letter on it, and Enter, a control key, an arrow, a paste or a full-screen
program starts over; a password prompt never echoes, so a password is never drawn. Output that
does not start with what was typed, or no answer within a second, drops the guess.

The page draws only when its own state changes: the console's once-a-second clock does not
redraw it (`memo`), and the terminal fits its size at most once per animation frame.

## Metrics history

The live charts show the last five minutes, held in the agent's memory. Usage shows up to 30 days,
which the agent records itself: once a minute it reads `/proc` and `statfs`, starting no process
and needing no package. Each sample holds CPU, load, memory, swap, the used share of `/` and of the
audit disk, disk and network rates, and the process count. Rates are the difference between two
minutes on a monotonic clock; a counter that went backwards gives no value, never 0.

One file per UTC day, one JSON line per minute, in `/var/lib/vps/metrics` (the agent's
`StateDirectory`, mode 0700), so history survives restarts and deploys. Today and the 30 days before
it are kept: at most 384 KiB a day and 12 MiB in all. A damaged line costs that one minute. When the
agent cannot write, everything else keeps working and the page says it is not recording.

`GET metrics/history?range=` ([API-ROUTES](../reference/API-ROUTES.md)) answers in whole steps:

| Range | Bucket | Buckets |
|---|---|---|
| `1h` | 1 minute | 60 |
| `24h` | 2 minutes | 720 |
| `7d` | 14 minutes | 720 |
| `30d` | 1 hour | 720 |

A bucket holds each value's average, and the highest minute of CPU, memory, disk and network, which
the chart draws dotted. A minute without a sample leaves a gap; nothing is interpolated. The agent
reads a range from disk at most every 20 seconds. `/dashboard/vps/history` opens Usage.

## Local preview

`npm run dev` opens an SSH forward to the agent and serves the console on a local port, signed with a
dev key that only reads. Every control shows; pressing one that changes the server gets the Worker's
refusal. Access edits save to the local test database.

## Key code paths

- Places, pages, icons, capabilities, Find: `src/ui/pages.ts`; the shell: `src/ui/shell/`.
- Home: `src/ui/day-view.ts`, `src/ui/home-view.ts`, read by `src/ui/needs.ts`; Server: `src/ui/server-view.ts`;
  the side panel: `src/ui/panel-view.ts`; Work: `src/ui/work-view.ts`.
- One screen per page: `src/ui/screens/`; the drawings: `src/ui/components/drawings.tsx`.
- The live stream and its reconnects: `openStream` and `openMetrics` in `src/ui/api.ts`; the
  hidden-tab rule: `useInterval` and `whileVisible` in `src/ui/hooks.ts`.
- The Terminal: `src/ui/terminal-*.ts`, `agent/src/websocket.ts`; `/api/me` and the proxy:
  `src/http/router.ts`; the agent's answers: `contract/views.ts`.
- Metrics history: `contract/metrics-history.ts`, `agent/src/recorder.ts`, `agent/src/history-store.ts`.
