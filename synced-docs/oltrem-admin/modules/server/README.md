# @oltrem/server

Linux servers run from the portal by an agent that calls out over HTTPS (no open port or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions, switched off (`src/switch.ts`, `KIT-E-4604`) until an API key alone runs them. The portal never holds a Claude login. Plane 37, errors `4601` to `4607`,
migrations `0173`, `0203`, `0240` to `0242`, `0293`. Wire it with `createServer({ index, bindings, link, alerts })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in),
`server.inspect`, `server.logs`, `server.power` (Terminal, Files, end a process, restart; fresh sign-in),
and on top of it `server.root` (work as root or an account equal to it), `server.database`, `server.web` and
`server.doors` (firewall and ordinary accounts; the rest needs `server.root` too).

Connect a server makes a one-hour, one-use `curl` line for `/hooks/server/install.sh`, with sudo
(a system service, with a root Terminal and Files unless `--limited`) or without (a user service, or a loop crontab restarts with
no tasks). `src/connect-ways.tsx` has it for a cloud. The agent
(POSIX sh) joins at `/hooks/server/join`, then posts `key=value` lines to `/hooks/server/check-in`.
An offline server or an older sh agent gets a new line for its same row (`rejoins`). Codes and tokens are kept as SHA-256 only. The server row is written on a change, else every 15 minutes with a history point; 20 minutes without one is Offline. Time online comes from the audit log (`readOnline`). Agent and portal both refuse to touch the units of the ways in, the network, firewalls, tunnels, systemd and the agent (`DENIED` in `src/agent.ts`), by any name.

Removed in the portal, the agent deletes itself; `uninstall` posts `/hooks/server/leave`.

Terms: a server is connected only once a person with `server.admin` accepted the Server
Access Terms and the installer got its own yes. A new version, in `src/terms-text.ts`, is asked for again; `server_terms` keeps who accepted
which, where and its hash. `/hooks/server/terms` shows them.

Found (agent 2.2): containers, services, open ports, websites and the scripts in
`/etc/oltrem-agent/scripts`; the page's apps and buttons follow from it (`src/catalogue.ts`).

Security (agent 2.3): SSH settings, firewall, automatic updates, the accounts with a shell, their
keys by name and fingerprint, and the week's SSH sign-ins. Kept on the server's row,
personal data, shown with `server.inspect` alone.
`src/checks.ts` judges it. A new account, administrator or key is listed for 30 days and,
if switched on, alerted without names.

Changing who gets in (agent 2.7, `src/doors.ts`): accounts (add with a key, administrator, lock, remove),
keys, SSH's password and root settings, and firewall rules (ufw, firewalld or iptables; nftables is only
read). Each is a power task of a person with `server.doors`, as an administrator there (checked twice). Without `server.root` it says `plain`: the agent then asks sudo whether the account is ordinary. The agent refuses what leaves no administrator able to sign in or shuts SSH's port, writes only its own files (`90-oltrem-<uid>`, `00-oltrem.conf`) and puts back what did not take, or a firewall change after which it cannot reach the portal (2.9).

Web addresses (agent 2.10, `src/web-pane.tsx`): the live stream `web` sends each one's hourly sums, errors and most asked paths from nginx's log, never who asked. `web.add` (`server.web`) checks name, port and firewall, installs nginx and Certbot, writes only `conf.d/oltrem-<name>.conf` and takes a certificate; what fails is put back. `web.remove` takes off only those.

Who may open a server (`src/access.ts`, `server_access`): `all` who hold the rights, or `chosen` people,
each with a list of rights (`RIGHTS`;
an old row's level stands for its list), as one account and until a time; with nobody chosen the Vendor
alone. The list only takes away from the role. Every way in names the right it needs to `hostOf`; a server not theirs answers 404. Only the Vendor changes this or gives an account equal to root; nobody changes their own row or gives an account not theirs. The account limits the Terminal and Files alone. A change closes what they have open. `tellKeepers` tells the Vendor's people and the Owners of wider access, the tools
switched on, and root from a new browser.

AI apps (`src/ai-keys.ts`): the Vendor lets one API key in, server by server, to look (`view`) or also ask
for everyday tasks (`operate`), kept in `server_access`; `createKeyFloor` gives its account the matching
rights. Each task waits under Approvals (`held.words`) for someone who may run it there (`held.may`); a
direct call is refused. A key never opens logs, accounts, live views, the Terminal or Files.

Terminal and Files: the install line, or `oltrem-agent power on <user>` at the server, writes
`GRANT='full'`; then the portal can switch them on (`server.admin`, a person, audited); `power off`
there ends it. The person picks the account (`src/as-choice.tsx`), never one above that user; root opens with a reason kept in the audit log, or by the Vendor's choice (`server_hosts.root_rule`) without one or for nobody. A missing right is asked for there (`src/ask-right.tsx`).
A window closes after 5, 15 or 30 idle minutes, an hour or a sign-out. Opening and each file read or changed is audited. Agent 2.8 keeps what a Terminal showed (never unseen typing) in `/var/log/oltrem/terminal` and each step in `actions.log` there, for root alone, 30 days. Agent 2.9 sends each record's SHA-256 (`server.terminal-recorded`); `server.root` plays it on the Terminal page, which says when it no longer fits (`src/records-pane.tsx`).
Each file step walks its path folder by folder (`agent/reach.go`): a link is followed only if the system or that user made it.

Cut connection (`cut` in `src/power.ts`): windows close and the server's key is refused until a new
line; a server that calls from another provider's network is told of (`server.network`).
One server's writes have their own budget (`LINK.burst`, `refillMs` in `src/link.ts`): past it a frame is not kept and a new link is refused.

Databases (agent 2.5.1, `src/databases-page.tsx`): a third window beside the Terminal and Files, under the
same switch and `server.database`. The agent asks each engine itself, on the server and in containers; names are checked values, never typed SQL. Agent 2.8 finds SQLite files and reads a table 50 rows at a time, read-only, secrets masked, each table audited. A new password reaches only the window that asked. Backups
(`db.backup`, `db.nightly`) stay on the server in `/var/backups/oltrem`, one a day for seven days.
`stack.install` takes only the names in `STACK`, from the system's packages.

Copies (agent 2.6, `src/copies.ts`, `agent/copies.go`): `db.copies`, off until
switched on, sends each database's newest backup to `POST /hooks/server/copy` in 64 MiB parts, signed
and checked by sha256; one cut off goes on where it was. They lie in the portal's bucket at `server/copies/`, not encrypted by the portal; limits in `LIMITS.copies`. The databases right downloads or deletes one, never an AI app. A removed server's copies go after 30 days.

Place (`src/place.ts`): the cloud, region, zone and machine type, from the machine's own files and its
cloud's metadata address, else whose network the link comes from.

Pages `/servers`, `/servers/connect`, `/servers/terms`, `/servers/:id` (`?tab=`, `?app=`,
`/terminal`, `/files`), `/claude`; what a person can do there is one list (`src/doing.tsx`); jobs `server.expire`, `server.watch` and `server.prune`; tables
`server_hosts`, `server_history`, `server_tasks`, `server_terms`, `server_access`.

Live view (agent 2.1): `GET /hosts/:id/live?streams=` is a same-origin WebSocket into the server's
`ServerLink`, which tells the agent to `watch` only while a browser does: `server.inspect` for what
runs, `server.logs` (fresh sign-in) for logs. The right is asked again every five minutes. Log lines and
what a task answers are masked on the server (`agent/mask.go`). No live frame is stored.

Agent 2.x (`agent/`) holds a WebSocket, one `ServerLink` per server (`SERVER_LINK`).
One server's share of the database: 20 links in ten minutes, 600 messages a minute, each kind that writes once in ten seconds.

Graphs (`src/lanes.tsx`): `GET /hosts/:id/history?range=1h|24h|7d|30d`, 30 days kept, network from agent 2.x; 1h comes from the link. The figures (`src/strip.tsx`) open on a press; `GET /hosts/:id/traffic` is bytes by day. `server.watch` (5
minutes) raises and clears one alert per server and kind (CPU, memory, disk, offline, website), and
checks up to 20 websites a run.
