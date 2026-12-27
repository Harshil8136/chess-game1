# @oltrem/server

Linux servers run from the portal by an agent that calls out over HTTPS (no open port or SSH): live state, chosen services, and Claude Code Remote Control
sessions, switched off (`src/switch.ts`, `KIT-E-4604`) until an API key alone runs them. Plane 37, errors `4601` to `4607`. Wire it with `createServer({ index, bindings, link, alerts })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in),
`server.inspect`, `server.logs`, `server.power` (Terminal, Files, end a process, restart; fresh sign-in),
and on top of it `server.root` (work as root or an account equal to it), `server.database`, `server.web`, `server.apps` and
`server.doors` (firewall and ordinary accounts; the rest needs `server.root` too).

Connect a server makes a one-hour, one-use `curl` line for `/hooks/server/install.sh`, with sudo
(a system service, with root unless `--limited`) or without (a user service, or a crontab loop, no tasks).
Codes and tokens: SHA-256 only. 20 minutes of silence is Offline; time online is the audit log's (`readOnline`). Agent and portal both refuse to touch the units of the ways in, the network, firewalls, tunnels, systemd and the agent (`DENIED` in `src/agent.ts`), by any name.

The Servers page (`src/fleet.tsx`): one line that says what matters, then a row a server with its CPU of the last 24 hours by the half hour, read for all servers in one query (`readDay`) from the rows
kept every 15 minutes. Without contact the bars stop where it was lost and `/servers/:id/try` gives three steps in the side panel. The figures are read again each minute, only while the page is in front.

Terms: a server connects once a person with `server.admin` accepted the Server Access Terms and the installer got its yes. A new version (`src/terms-text.ts`) is asked for again; `server_terms` keeps who accepted
which, where and its hash. `/hooks/server/terms` shows them.

Found: containers, services, ports, websites and the scripts in `/etc/oltrem-agent/scripts`; each a row with its one button, what needs a look first (`src/things-page.tsx`, `src/catalogue.ts`).

Security (agent 2.3): SSH settings, firewall, automatic updates, the accounts with a shell, their
keys by name and fingerprint, and the week's SSH sign-ins. Personal data: `server.inspect`.
`src/checks.ts` judges it. A new account or key is listed for 30 days (alerted if switched on).

Changing who gets in (agent 2.7, `src/doors.ts`): accounts, keys, SSH's password and root settings,
and firewall rules (ufw, firewalld or iptables; nftables is only read). Each is a person's power task with `server.doors`, as an administrator there. Without `server.root` it says `plain`: the agent then asks sudo whether the account is ordinary, as it does of each ordinary account it adds (2.17.2). The agent refuses what leaves no administrator able to sign in or shuts SSH's port, writes only its own files and puts back what failed, or a firewall change that cuts it off.

Web addresses (agent 2.10, `src/web-things.tsx`): the live stream `web` sends sums from nginx's log, never who asked. `web.add` (`server.web`) checks name, port and firewall, installs nginx and Certbot, writes only `conf.d/oltrem-<name>.conf` and takes a certificate; what fails is put back.

Jobs and scripts (agent 2.11, `src/jobs.ts`, `src/scripts.ts`): the live stream `jobs` sends systemd's timers and cron's lines with the next and last times. `job.add` (`server.operate`, a person) makes a timer `oltrem-job-…` that does one of five everyday tasks (`JOB_TASKS`), checked again by the agent each time it runs; it stays when its maker's right goes. Any other is only paused. `server_scripts` (`0342`) keeps each version of a script, its text for `server.root` alone; `script.run` carries the sum of the text shown (another text is not run) and values as arguments. A job never runs one that asks.

Who may open a server (`src/access.ts`, `server_access`): the people on its list, each with rights
(`RIGHTS`), as one account and until a time, and the Vendor; anyone else gets 404. The list only takes
away. With `grant` (`src/grant.ts`, the Vendor alone) the same call gives the capabilities too, widens
no other server, and ends what none needs, in one batch. Only the Vendor gives an account
equal to root; nobody changes their own row or gives more than they hold. All of it is chosen in Users
and access (`packages/screens/src/who.tsx`: Platform for the Vendor, Servers for whoever looks after
one), read and saved in one call (`/reach`); a server's Settings only says who. A change closes what they have
open. `tellKeepers` tells the Vendor and the Owners of wider access and root from a new browser.

AI apps (`src/ai-keys.ts`): the Vendor lets one API key in, server by server, to look (`view`) or also ask
for everyday tasks (`operate`), kept in `server_access`; `createKeyFloor` gives its account the matching
rights. Each task waits under Approvals (`held.words`) for someone who may run it there (`held.may`); a
direct call is refused. A key never opens logs, accounts, live views, the Terminal or Files.

Terminal and Files: the install line, or `oltrem-agent power on <user>` at the server, lets the portal switch them on (`server.admin`, audited); `power off` there ends it. The person picks the account, never above that user; root opens with a reason kept in the audit log, or as the Vendor chose (`root_rule`): without one, or nobody. A container's shell (`agent/box.go`) takes the same as root.
A window closes when idle, after an hour, or at once at a sign-out or a block; opening and file steps audited. A Terminal (`src/away.ts`) outlives its page; only its person, browser and account get it back. What it showed stays in `/var/log/oltrem/terminal`, each step in `actions.log` there, 30 days; the portal keeps its SHA-256 and `server.root` plays it. A file sent in goes by Files; kept commands: `src/commands.ts`. `src/done-page.tsx` has that log.
A file step (`agent/reach.go`) follows a link only if the system or that user made it. Agent 2.14 keeps what a change or deletion took away in `/var/log/oltrem/files` (`agent/was.go`): 30 days, 100 MB in all, read by the account itself and given again only to it and root.

The line (`src/line-pane.tsx`, `src/line.ts`): `cut` closes every window and refuses the server's key
until a new line. `link.key` (agent 2.14) has the server make a new key, signed for that one task; the old one is refused at once. An administrator sees who has a window open and may end it. Another provider's network is told of (`server.network`); with `hold` on, no task is sent and no window opens until an administrator says it is fine.
One server's writes have a budget (`LINK.burst`): past it a new link is refused. Unwatched figures read no row.

Apps (agent 2.13, `src/app-rows.tsx`, `agent/apps.go`, `agent/appadd.go`): root's own compose files. `app.update` takes a copy, starts the newer image and puts the old one back when it does not answer; `app.back` goes to a copy (7 days). `app.add` puts in one of the list in `agent/appadd.go`, each image pinned by its digest, behind an address of its own (then `server.web` too). The daily look and an app's small updates by itself are off at first. An app's first sign-in stays on the server a week and reaches only the window that asked.

Databases (`src/databases-page.tsx`, rows in `src/db-things.tsx`): a third window, under `server.database`. Data is only read (`src/browse-pane.tsx`, `agent/peek.go`), masked, audited; search, download and hidden values want `server.data`; stars stay in the browser. A new password reaches only the window that asked. Every engine shows, or why not (`agent/dbfind.go`); `letin` (2.17) makes a PostgreSQL that asks for a password a read-only login, kept in `/var/backups/oltrem/.logins`, and adds one `pg_hba.conf` line. Backups stay beside it 7 days; one runs at a time, from a held button (`src/keep-pane.tsx`).
Brought back (agent 2.12, `src/back-pane.tsx`, `agent/restore.go`): `db.restore` makes it beside today's, or in its place: that one gets another name, then is copied to `before/` (7 days): nothing written meanwhile is lost. A login with at most its owner's rights reads it. SQLite files too (2.18, `agent/sqliteback.go`), in place only while nothing has one open. `db.try`, `db.trial` (Sundays, off).

Copies (agent 2.6, `src/copies.ts`, `agent/copies.go`): `db.copies`, off until
switched on, sends each database's newest backup to `POST /hooks/server/copy` in signed 64 MiB parts. They lie at `server/copies/`, not encrypted.

What each task is called: `src/task-words.ts`; what was done, in words: `src/acts.ts`.

Live view (agent 2.1): `GET /hosts/:id/live` goes into the `ServerLink`, which has the agent `watch` only while a browser does: `server.inspect` or
`server.logs` (fresh sign-in). `parts` (2.18, `agent/parts.go`): why it is slow or full. Log lines and answers are masked on the server (`agent/mask.go`).

Graphs (`src/lanes.tsx`): 30 days kept; the last hour comes from the link. `server.watch` (5
minutes) raises and clears one alert per server and kind, and checks up to 20 websites a run.
