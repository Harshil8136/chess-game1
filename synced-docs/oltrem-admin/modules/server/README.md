# @oltrem/server

Linux servers run from the portal by a small agent that calls out over HTTPS (no tunnel, open port
or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions. The portal never holds a Claude login. Off at first. Plane 37, errors `4601` to `4603`,
migration `0173`. Wire it with `createServer({ index, bindings })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in).

Connect a server makes a one-hour, single-use `curl` line for `/hooks/server/install.sh`, with sudo
(a system service) or without (a user service when linger is on, else a loop crontab restarts; no
system services, packages or system logs, and in the crontab case no tasks at all). The agent
(POSIX sh) joins at `/hooks/server/join`, then posts `key=value` lines to `/hooks/server/check-in`.
Codes and tokens are kept as SHA-256 only. The server row is written on a change of state, result or version, else every 15 minutes with a history point; 20 minutes without a write is Offline. Only connect, back, task done and upgrade are audited. An idle agent is told `every 300` unless a task moves or the Servers page was read in the last 5 minutes. The agent and
the portal both refuse sshd, systemd-*, dbus, networking, cloudflared and the agent itself. The
agent has not yet run on a live systemd server: the Vendor's first use is its check.

Removing from the portal keeps the token's hash, so the agent's next check-in is answered
`uninstall` and it deletes itself; `uninstall` on the server posts `/hooks/server/leave` first.

Pages `/servers`, `/servers/:id`, `/claude`; jobs `server.expire` and `server.prune`; tables
`server_hosts`, `server_history`, `server_tasks`.

Agent 2.x (`agent/`) holds a WebSocket, one `ServerLink` per server (`SERVER_LINK`).
One server's share of the database: 20 links in ten minutes, 60 messages and 10 writes a minute.
The link, join and updates go through `HTTPS_PROXY` when the agent's own environment sets it.
