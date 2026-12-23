# @oltrem/server

Linux servers run from the portal by a small agent that calls out over HTTPS (no tunnel, open port
or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions, switched off (`src/switch.ts`, `KIT-E-4604`) until they can run with an API key alone, on
the owner's yes. The portal never holds a Claude login. Off at first. Plane 37, errors `4601` to `4607`,
migrations `0173`, `0203`, `0240` to `0242`, `0293`. Wire it with `createServer({ index, bindings, link, alerts })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in),
`server.inspect`, `server.logs`, `server.power` (Terminal, Files, end a process, restart; fresh sign-in).

Connect a server makes a one-hour, single-use `curl` line for `/hooks/server/install.sh`, with sudo
(a system service; the Terminal and Files as root, or `--limited` without them) or without (a user service when linger is on, else a loop crontab restarts with
no tasks; no system services, packages or system logs). `src/connect-ways.tsx` gives the same line as
a script for a cloud's start-up box or its Run command, with `--accept-terms`. The agent
(POSIX sh) joins at `/hooks/server/join`, then posts `key=value` lines to `/hooks/server/check-in`.
A server offline or on an older sh agent gets a new line for the same row (`rejoins` in `src/release.ts`): name, history and settings stay. Codes and tokens are kept as SHA-256 only. The server row is written on a change of state, result or version, else every 15 minutes with a history point; 20 minutes without a write is Offline. Time online comes from the audit log (`readOnline`), to about 15 minutes. An idle agent is told `every 300` unless a task moves or the Servers page was read in the last 5 minutes. The agent and
the portal both refuse the ways in, the network, firewalls, tunnels, systemd's own and the agent itself
(`DENIED` in `src/agent.ts`), the agent under every name systemd knows a unit by.

Removed in the portal, the agent's next check-in is answered `uninstall` and it deletes itself;
`uninstall` on the server posts `/hooks/server/leave` first.

Terms: a server is connected, and acted on, only once a person with `server.admin` accepted the Server
Access Terms in the portal and the installer got its own yes. Text and version are `src/terms-text.ts`
alone: a new version is a new entry there and is asked for again; `server_terms` keeps who accepted
which, where and the text's hash. `/hooks/server/terms` shows them.

Found (agent 2.2): containers, services, open ports, websites and the scripts in
`/etc/oltrem-agent/scripts`; the page's apps and buttons follow from it (`src/catalogue.ts` knows
each app). A task is one kind about one thing the server itself reported, never free text.

Security (agent 2.3): SSH settings, firewall, automatic updates, the accounts with a shell, their
keys by name and fingerprint, and the week's SSH sign-ins. The last word is one value on the server's
row, personal data (names, addresses) shown with `server.inspect` alone and gone with the row.
`src/checks.ts` judges it. A new account, administrator or key is listed for 30 days and, when
switched on, alerted without names.

Agent 2.4: `disk.folders` answers the largest folders and files, for `server.operate` alone (names in
people's homes); `src/disk-parts.ts` reads it. `certs.renew` runs certbot, where certbot has any.

Who may open a server (`src/access.ts`, `server_access`): `all` who hold the rights, or `chosen` people,
each `view`, `operate` or `full`, as one account and until a time; with nobody chosen the Vendor alone. A
level only takes away. Every way in by an id goes through `hostOf` with the level it needs, and a server
that is not the person's answers 404; `test/access.test.ts` walks every route. Only the Vendor changes the
mode or gives an account that equals root; nobody changes their own row or gives an account that is not
theirs. The account limits the Terminal and Files alone: tasks run as the agent. A change closes what the
person has open. The Vendor's people and the Owners are told (`tellKeepers`) of wider access, of the tools
switched on, and of root from a browser new to that person; alerts and the audit log still name every server.

AI apps (`src/ai-keys.ts`): the Vendor lets one API key in, server by server, to look (`view`) or also ask
for everyday tasks (`operate`), kept in `server_access`; `createKeyFloor` gives its account the matching
rights. Each task waits under Approvals (`held.words`) for someone who may run it there (`held.may`); a
direct call is refused. A key never opens logs, accounts, live views, the Terminal or Files.

Terminal and Files: the install line, or `oltrem-agent power on <user>` at the server, writes
`GRANT='full'`; only then can the portal switch them on (`server.admin`, a person, audited). Without it
the portal can only switch them off, and `power off` at the server takes the grant away. They run as
that user (agent 2.5: or as another account the portal names, never above it).
A window closes after 15 idle minutes, an hour, or its person's sign-out. Who opened it and each file
read or changed is audited; what is typed or shown never is. A program detached in the Terminal
(`nohup`, `setsid`) goes on, as over SSH.
Each file step walks its path one folder at a time and holds it open (`agent/reach.go`, agent 2.5.2): a link
on the way is followed only when the system or that user made it, so nobody's folder leads a save elsewhere.

One server's writes to the database have a budget of their own (`LINK.burst`, `refillMs` in `src/link.ts`):
sixty at once, then one a minute. Past it a frame is answered and not kept, and a new link is refused.

Databases (agent 2.5.1, `src/databases-page.tsx`): a third window beside the Terminal and Files, under the
same switch and `server.power`. The agent asks each engine itself, as `postgres` over its socket or `root` in
MySQL, on the server and in containers; names go in as checked values, never as typed SQL. A new password is
made on the server, reaches only the window that asked, and is in no row, log or audit entry. Backups
(`db.backup`, `db.nightly`) stay on the server in `/var/backups/oltrem`, one a day for seven days.
`stack.install` takes only the names in `STACK`, from the system's packages.

Copies (agent 2.6, `src/copies.ts`, `agent/copies.go`): `db.copies`, off until a person with full access
switches it on, sends each database's newest backup to `POST /hooks/server/copy` in 64 MiB parts, each call
signed with the server's key and each part checked by its sha256; one cut off goes on where it was. They lie
in the portal's own bucket at `server/copies/`, not encrypted by a key of the portal's; the limits are
`LIMITS.copies`, and the last copy of a day stays by the portal's own clock. The switch is kept in
`server_hosts.copies` too: the hook takes nothing from a server the portal was not asked to copy. Only full access downloads or deletes one, never an AI app. Switching the power tools off at
the server stops them; a removed server's copies go after 30 days.

Place (agent 2.5): the cloud, region, zone and machine type, read from the machine's own files and its
cloud's metadata address; with none, whose network the link comes from (`src/place.ts`).

Pages `/servers`, `/servers/connect`, `/servers/terms`, `/servers/:id` (`?tab=`, `?app=`,
`/terminal`, `/files`), `/claude`; jobs `server.expire`, `server.watch` and `server.prune`; tables
`server_hosts`, `server_history`, `server_tasks`, `server_terms`, `server_access`.

Live view (agent 2.1): `GET /hosts/:id/live?streams=` is a same-origin WebSocket into the server's
`ServerLink`, which tells the agent to `watch` only while a browser does: `server.inspect` for what
runs, `server.logs` (fresh sign-in) for logs. The right is asked again every five minutes. Log lines and
what a task answers are masked on the server (`agent/mask.go`). No live frame is stored.

Agent 2.x (`agent/`) holds a WebSocket, one `ServerLink` per server (`SERVER_LINK`).
One server's share of the database: 20 links in ten minutes, 600 messages a minute, and each kind of message that writes once in ten seconds.
The link, join and updates go through `HTTPS_PROXY` when the agent's own environment sets it.

Graphs: `GET /hosts/:id/history?range=1h|24h|7d|30d`, 30 days kept, network rates from the 2.x
agent's counters (none from 1.x); 1h comes from the link's last 60 readings. `server.watch` (5
minutes) raises and clears one alert per server and kind (CPU, memory, disk, offline, website), and
checks up to 20 websites a run. A 1.x server's alerts come later: its figures
are as old as its last written row.
