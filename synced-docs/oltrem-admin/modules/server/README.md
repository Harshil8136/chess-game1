# @oltrem/server

Linux servers run from the portal by an agent that calls out over HTTPS (no open port or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions, switched off (`src/switch.ts`, `KIT-E-4604`) until an API key alone runs them. Plane 37, errors `4601` to `4607`. Wire it with `createServer({ index, bindings, link, alerts })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in),
`server.inspect`, `server.logs`, `server.power` (Terminal, Files, end a process, restart; fresh sign-in),
and on top of it `server.root` (work as root or an account equal to it), `server.database`, `server.web`, `server.apps` and
`server.doors` (firewall and ordinary accounts; the rest needs `server.root` too).

Connect a server makes a one-hour, one-use `curl` line for `/hooks/server/install.sh`, with sudo
(a system service, with root unless `--limited`) or without (a user service, or a crontab loop with no tasks).
Codes and tokens are kept as SHA-256 only. 20 minutes without a word is Offline. Time online comes from the audit log (`readOnline`). Agent and portal both refuse to touch the units of the ways in, the network, firewalls, tunnels, systemd and the agent (`DENIED` in `src/agent.ts`), by any name.

Terms: a server is connected only once a person with `server.admin` accepted the Server Access Terms and the installer got its yes. A new version, in `src/terms-text.ts`, is asked for again; `server_terms` keeps who accepted
which, where and its hash. `/hooks/server/terms` shows them.

Found: containers, services, ports, websites and the scripts in `/etc/oltrem-agent/scripts`; the page's buttons follow from it (`src/catalogue.ts`).

Security (agent 2.3): SSH settings, firewall, automatic updates, the accounts with a shell, their
keys by name and fingerprint, and the week's SSH sign-ins. Personal data, shown with `server.inspect` alone.
`src/checks.ts` judges it. A new account or key is listed for 30 days (alerted if switched on).

Changing who gets in (agent 2.7, `src/doors.ts`): accounts (add with a key, administrator, lock, remove),
keys, SSH's password and root settings, and firewall rules (ufw, firewalld or iptables; nftables is only
read). Each is a power task of a person with `server.doors`, as an administrator there (checked twice). Without `server.root` it says `plain`: the agent then asks sudo whether the account is ordinary. The agent refuses what leaves no administrator able to sign in or shuts SSH's port, writes only its own files (`90-oltrem-<uid>`, `00-oltrem.conf`) and puts back what did not take, or a firewall change after which it cannot reach the portal (2.9).

Web addresses (agent 2.10, `src/web-pane.tsx`): the live stream `web` sends each one's hourly sums, errors and most asked paths from nginx's log, never who asked. `web.add` (`server.web`) checks name, port and firewall, installs nginx and Certbot, writes only `conf.d/oltrem-<name>.conf` and takes a certificate; what fails is put back. `web.remove` takes off only those.

Jobs and scripts (agent 2.11, `src/jobs.ts`, `src/scripts.ts`): the live stream `jobs` sends systemd's timers and cron's lines with the next and last times. `job.add` (`server.operate`, a person) makes a timer `oltrem-job-…` that does one of five everyday tasks (`JOB_TASKS`), checked again by the agent each time it runs; it stays when its maker's right goes. Any other is only paused. `server_scripts` (`0342`) keeps each version of a script, its text for `server.root` alone; `script.save` puts one there. `script.run` carries the sum of the text shown (another text is not run) and values as arguments, only for a text the portal saved and as many as it asks for. A job never runs one that asks.

Who may open a server (`src/access.ts`, `server_access`): `all` who hold the rights, or `chosen` people,
each with a list of rights (`RIGHTS`;
an old row's level stands for its list), as one account and until a time; with nobody chosen the Vendor
alone. The list only takes away from the role. Every way in names the right it needs to `hostOf`; a server not theirs answers 404. Only the Vendor changes this or gives an account equal to root; nobody changes their own row or gives an account not theirs. The account limits the Terminal and Files alone. A change closes what they have open. `tellKeepers` tells the Vendor's people and the Owners of wider access, the tools
switched on, and root from a new browser.

AI apps (`src/ai-keys.ts`): the Vendor lets one API key in, server by server, to look (`view`) or also ask
for everyday tasks (`operate`), kept in `server_access`; `createKeyFloor` gives its account the matching
rights. Each task waits under Approvals (`held.words`) for someone who may run it there (`held.may`); a
direct call is refused. A key never opens logs, accounts, live views, the Terminal or Files.

Terminal and Files: the install line, or `oltrem-agent power on <user>` at the server, lets the portal switch them on (`server.admin`, a person, audited); `power off` there ends it. The person picks the account (`src/as-choice.tsx`), never one above that user; root opens with a reason kept in the audit log, or by the Vendor's choice (`server_hosts.root_rule`) without one or for nobody. A missing right is asked for there (`src/ask-right.tsx`).
A window closes when idle, after an hour or at a sign-out. Opening and each file step is audited. Agent 2.8 keeps what a Terminal showed (never unseen typing) in `/var/log/oltrem/terminal` and each step in `actions.log` there, for root alone, 30 days. Agent 2.9 sends each record's SHA-256 (`server.terminal-recorded`); `server.root` plays it (`src/records-pane.tsx`). Logs, What was done (`src/done-page.tsx`) is that audit log for one server, with the SSH sign-ins the agent reads marked as not through Oltrem.
A file step (`agent/reach.go`) follows a link only if the system or that user made it.

Cut connection (`cut` in `src/power.ts`): windows close and the server's key is refused until a new
line; a server that calls from another provider's network is told of (`server.network`).
One server's writes have a budget (`LINK.burst`): past it a new link is refused.

Apps (agent 2.13, `src/apps-pane.tsx`, `agent/apps.go`, `agent/appadd.go`): what runs from a compose file of root's own. `app.update` takes a copy, starts the newer image and puts the old one back when it does not answer; `app.back` goes to a copy (7 days). `app.add` puts in one of the list in `agent/appadd.go`, each image pinned by its digest, behind an address of its own (then `server.web` too). The daily look and an app's small updates by itself are off at first. An app's first sign-in stays on the server a week and reaches only the window that asked.

Databases (agent 2.5.1, `src/databases-page.tsx`): a third window, under `server.database`. Names are checked values, never typed SQL. Agent 2.8 finds SQLite files and reads a table 50 rows at a time, read-only, masked, audited. A new password reaches only the window that asked. Backups stay in `/var/backups/oltrem`, one a day for seven days.
Brought back (agent 2.12, `src/back-pane.tsx`, `agent/restore.go`): `db.restore` makes the database beside today's, or puts it in its place once a copy of now is in `before/` (7 days). A login made for it, with its owner's rights at most, reads it back; what needs an administrator (several owners, MySQL's views, triggers, routines) is left to the Terminal. `db.try`, `db.trial` (Sundays, off at first).

Copies (agent 2.6, `src/copies.ts`, `agent/copies.go`): `db.copies`, off until
switched on, sends each database's newest backup to `POST /hooks/server/copy` in signed 64 MiB parts; one cut off goes on. They lie in the bucket at `server/copies/`, not encrypted by the portal; limits in `LIMITS.copies`.

What a person can do on a server is one list (`src/doing.tsx`). Jobs `server.expire`, `server.watch` and `server.prune`; tables `server_*`.

Live view (agent 2.1): `GET /hosts/:id/live` is a WebSocket into the server's `ServerLink`, which asks the agent to `watch` only while a browser does: `server.inspect` for what
runs, `server.logs` (fresh sign-in) for logs. The right is asked again every five minutes. Log lines and
what a task answers are masked on the server (`agent/mask.go`).

Graphs (`src/lanes.tsx`): 30 days kept; the last hour comes from the link. `server.watch` (5
minutes) raises and clears one alert per server and kind (CPU, memory, disk, offline, website), and
checks up to 20 websites a run.
