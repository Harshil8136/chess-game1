# @oltrem/server

Linux servers run from the portal by a small agent that calls out over HTTPS (no tunnel, open port
or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions, switched off (`src/switch.ts`, `KIT-E-4604`) until they can run with an API key alone, on
the owner's yes. The portal never holds a Claude login. Off at first. Plane 37, errors `4601` to `4606`,
migrations `0173`, `0203`, `0240` to `0242`. Wire it with `createServer({ index, bindings, link, alerts })`.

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

Removing from the portal keeps the token's hash, so the agent's next check-in is answered
`uninstall` and it deletes itself; `uninstall` on the server posts `/hooks/server/leave` first.
An agent already there runs again when a new line cannot join (not one kept by crontab).

Terms: a server is connected, and acted on, only once a person with `server.admin` (never a key) has
accepted the Server Access Terms in the portal and the installer got its own yes. The text and its
version are `src/terms-text.ts` alone: a new version is a new entry there and is asked for again;
`server_terms` keeps who accepted which version, where and the text's hash. `/hooks/server/terms`
shows them without a sign-in.

Found (agent 2.2): containers, services, open ports, websites and the scripts in
`/etc/oltrem-agent/scripts`; the page's apps and buttons follow from it (`src/catalogue.ts` knows
each app). A task is one kind about one thing the server itself reported, never free text.

Security (agent 2.3): SSH settings, firewall, automatic updates, the accounts with a shell, their
keys by name and fingerprint, and the week's SSH sign-ins. The last word is one value on the server's
row, personal data (names, addresses) shown with `server.inspect` alone and gone with the row.
`src/checks.ts` judges it. A new account, administrator or key is listed for 30 days and, when its
limit is switched on, alerted without names; keys that can no longer be read are told too.

Agent 2.4: `disk.folders` answers the largest folders and files, for `server.operate` alone (names in
people's homes); `src/disk-parts.ts` reads it. `certs.renew` runs certbot, where certbot has any.

Terminal and Files: the install line, or `oltrem-agent power on <user>` at the server, writes
`GRANT='full'`; only then can the portal switch them on (`server.admin`, a person, audited). Without it
the portal can only switch them off, and `power off` at the server takes the grant away. They run as
that user (agent 2.5: or as another account the portal names, never above it). A window closes after 15 idle minutes, after an hour, and
within three minutes of its person's sign-out or lost right. Who opened it, how long, and each file
read or changed is audited; what is typed or shown never is. A program detached in the Terminal
(`nohup`, `setsid`) goes on, as over SSH.

Place (agent 2.5): the cloud, region, zone and machine type, read from the machine's own files and its
cloud's metadata address; with none, whose network the link comes from (`src/place.ts`).

Pages `/servers`, `/servers/connect`, `/servers/terms`, `/servers/:id` (`?tab=`, `?app=`,
`/terminal`, `/files`), `/claude`; jobs `server.expire`, `server.watch` and `server.prune`; tables
`server_hosts`, `server_history`, `server_tasks`, `server_terms`.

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
