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
`/dashboard/vps/<id>`, and never changes, so old links and bookmarks keep working. **Find**
opens any page and knows its old name.

| Place | Page | Id | Needs | Answers |
|---|---|---|---|---|
| Home | Home | `overview` | `host.view` | Does anything need me? |
| Code tests | Code tests | `code-tests` | `host.view` | How are my repositories holding up? |
| Work | Jobs | `jobs` | `host.view` | Did the jobs run, and what runs next? |
| Work | Sales | `sales` | `host.view` | Which companies do I contact today? |
| Work | Restore tests | `restore` | `host.view` | Do the backups restore? |
| Server | All | `server` | `host.view` | How is the server, at a glance? |
| Server | Usage | `metrics` | `host.view` | How busy is it, now and over 30 days? |
| Server | Apps | `apps` | `host.view` | Are the apps healthy? |
| Server | Services | `services` | `host.view` | What has failed, and what runs? |
| Server | Timers | `timers` | `host.view` | What starts by itself, and when? |
| Server | Processes | `processes` | `host.view` | What is using the machine? |
| Server | Updates | `packages` | `host.view` | Are updates or a reboot waiting? |
| Server | Disks | `storage` | `host.view` | Is any disk filling? |
| Server | Network | `network` | `host.view` | Is the tunnel up, and what listens? |
| Server | Security checks | `posture` | `security.view` | Is the server hardened? |
| Server | Health checks | `diagnostics` | `host.view` | Is the plumbing healthy? |
| Logs and files | Logs | `logs` | `logs.view` | What did the journal say? |
| Logs and files | Activity | `timeline` | `audit.view` | Who did what? |
| Logs and files | Alerts | `alerts` | `security.view` | What was flagged? |
| Logs and files | Files | `files` | `files.view` | Browse and change files |
| Logs and files | Log storage | `logstore` | `security.view` | How much room do logs take? |
| Access and terminal | Terminal | `terminal` | `terminal.ops` | A recorded shell |
| Access and terminal | Chrome | `chrome` | `browser.view` | What is Claude's Chrome doing? |
| Access and terminal | Recordings | `recordings` | `sessions.replay` | Replay a session |
| Access and terminal | People | `access` | `access.view` | Who may do what? |
| Access and terminal | API | `api` | `api.raw` | Raw read-only JSON |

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
  its last lines. System services carry plain names (`PLAIN` in `src/ui/things.ts`).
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

**Jobs** ([JOBS](JOBS.md)). A line a job: a bar a run in the owner's colour, as high as it was long, red
when it failed; its usual time, how many worked, its memory limit and what comes next. Then "Could a job start
now?" and the last runs, with every run of 30 days in a sheet. A press on a job opens its settings, limits,
schedule and controls. Run now, Stop, Restart, Pause and Resume need `jobs.run`; Block, Unblock, limits and
schedule need `jobs.manage`; output needs `logs.view`. A job that lists `secrets` (today the `sales` job, with
one key) has a **Keys** section: a key is written once, never shown again, and kept for every job that needs
it. `?job=<name>` opens a job; `?run=<job>/<run>` opens a run.

**Sales** (private: `features/SALES-BOT.md`). Who answered, then today's companies one at a time: why, the
message, its form, ready email, number or map, and Next company. Beside them the week's numbers against the mark where
research holds, the owner's own dates by day or town, and the follow-ups that fall due. Two closed lists name
the new shops the run added (or would add) and the ones it passed over, with the reason, so its choices can
be checked. A dry run, a blocked job or a report that cannot be read is said plainly.

**Restore tests** ([RESTORE-TESTS](RESTORE-TESTS.md)). Which copy is proven, or the running test step by step;
what was checked; each tested copy with its score and a dot a step, opening its report; and the test lab.
Cancel needs `restore.test`. Tests are started from the backup console.

**Server, All.** The machine: the ways in, and its processor, memory and disk as squares in the colour
of who holds them. Who holds the disk is not measured, so
it is one colour. Then each page of the place with its one figure.

**Usage** ([Metrics history](#metrics-history)). Ten measures on one time axis under what ran, live or over 1
hour, 24 hours, 7 or 30 days. Pointing at a moment reads every measure there. About holds the host facts.

**Apps.** Every app with its state, memory, address, check and restarts, those with issues first; a group folds
its members. A row opens its inspector: limits, version, keys, reset. Start, Restart, Pause, Resume and
Stop need `apps.control`; Block, limits, keys, version and reset need `apps.manage`; Deploy needs
`apps.deploy`. What each does: [ACTIONS](ACTIONS.md). A new version the console was built with shows its own
Install button (none today).

**Services.** What stopped, with why and Restart; then ours and the system's as tiles with plain names (the
unit's own name under them), and what ran once or is off folded away. A press opens the side panel; "Everything
about it" at its end holds the properties, dependencies, 100 journal lines and all controls. Restart, Start and
Stop need `services.control`; protected units show none.

**Timers.** The next 24 hours as a plan, a line a timer, soonest first, over the load of the same hours
yesterday. A start inside the code tests' usual run is marked.

**Processes.** Processes under who owns them, by memory or processor, with a search, the older views and a pause.

**Updates.** Security updates first with both versions, whether a restart waits, then every installed package by
size. Refresh and Upgrade need `packages.update`.

**Disks.** Each real disk against its two limits (amber 80%, red 90%, of space or inodes) and about when it is
full; what fills the main one, measured when asked; every mount in a sheet.

**Network.** The way in from the internet to the server, a day of traffic, and every listening port. A port that
listens beyond loopback is a warning: the console cannot see the cloud firewall that decides whether it is
reachable.

**Security checks.** A ring of every check, what passes in green and what does not standing out; then the fix list,
worst first, each with its step; who gets in; and the evidence in sheets (baseline, integrity, accounts, exposure).

**Health checks.** The way of an event from the server to its safe copy, a station a step; the websites and their
certificates; what it all depends on. Reboot needs `host.reboot` and an update that waits for it.

**Logs.** The journal by words, unit, priority and time, or live. A picture shows how many lines each minute had;
a drag on it narrows the time. Repeated lines fold into one. Login and sudo sources need `security.view`.

**Activity.** One day, midnight to midnight where the reader is, by who did it: people, Claude, releases and the server, each on its own line; then the visits,
each opening its commands, files and alerts.

**Alerts.** Seven such days as stacks; then what to look at and what is only good to know, in plain words, with the place
to go. Seen is kept in this browser. Each is also in Activity.

**Files.** Folders with a bar for size, preview, find and download (`files.download`); create, upload, rename and
delete (`files.write`) inside app source and config folders and the share
folder only. Secrets are refused. Downloads stop at 200 MB.

**Log storage.** See [LOG-STORAGE](LOG-STORAGE.md).

**Terminal.** One recorded session at a time, two open per person and four in all; it ends after 10
minutes without typing or 30 in all. The sudo account needs `terminal.admin`, within its
[hourly limits](../security/PERMISSIONS.md#hourly-limits). The page opens on "What do
you want to do?": your open sessions with their time left, six ready lines that only read, your own kept
lines (stored in this browser only), an empty terminal, a terminal as root, Claude on the server for
`terminal.admin`, and the last recorded sessions for `sessions.replay`. A line opens a session and is
written at the prompt, never run. A pasted line never presses Enter and more than one line is shown
first; an address in the output (http or https) is shown before it opens; a program's copy waits for a
press. The open terminal has Find, copy, paste, text size, full screen and, on a phone, a key row. Copy
all takes the newest 2,000 rows.

**Chrome.** The live screen of the sealed Chrome Claude uses on the server, with its start and stop, the
sites it may open, what it uses and who did what. Only an Owner or Vendor support sees it. Opening the
page only watches; **Take control** hands over the mouse and keyboard. On a phone it fills the whole
screen, in the phone's own shape: slide to scroll, tap to click, pinch to zoom, hold to select. Until Chrome is installed the page says so. The picture is drawn by noVNC, a
library this one page loads when it is opened. The rules: `features/BROWSER.md` (private).

**Recordings.** Sessions of up to 90 days. The list, the player and the commands side by side (on a phone
the list, then the player with the commands under it). One clock drives the terminal, a picture of how much
was on the screen and the marks, so going somewhere winds there. Speed, skipping quiet time, find, save as
text or data. The commands come from the audit record (`audit.view`), matched by account, session and time;
an error is marked only when the record of finished programs can mean no other command.

**People.** Each person as five groups of small bars, a bar a permission, with what was given and until when; each
role; and what every permission unlocks. Editing needs `access.manage`. The rules: [PERMISSIONS](../security/PERMISSIONS.md).

**API.** Any read route, its JSON as a tree that folds.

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
- One screen per page: `src/ui/screens/`, its words in `src/ui/<page>-view.ts`; the drawings: `src/ui/components/drawings.tsx`.
- The live stream and its reconnects: `openStream` and `openMetrics` in `src/ui/api.ts`; the
  hidden-tab rule: `useInterval` and `whileVisible` in `src/ui/hooks.ts`.
- The Terminal: `src/ui/terminal-*.ts`, `agent/src/websocket.ts`; `/api/me` and the proxy:
  `src/http/router.ts`; the agent's answers: `contract/views.ts`.
- Metrics history: `contract/metrics-history.ts`, `agent/src/recorder.ts`, `agent/src/history-store.ts`.
