# @oltrem/server

Linux servers run from the portal by a small agent that calls out over HTTPS (no tunnel, open port
or SSH): live state, start, stop or restart of chosen services, and Claude Code Remote Control
sessions. The portal never holds a Claude login. Off at first. Plane 37, errors `4601` to `4603`,
migration `0173`. Wire it with `createServer({ index, bindings })`.

Capabilities, all Vendor floor (granted per person, never by a role): `server.read`,
`server.operate`, `server.claude`, `server.admin` (connect, rename, remove; fresh sign-in).

Connect a server makes a one-hour, single-use `curl` line for `/hooks/server/install.sh`; the agent
(POSIX sh) joins at `/hooks/server/join`, then posts `key=value` lines to `/hooks/server/check-in`.
Codes and tokens are kept as SHA-256 only. No check-in for 3 minutes shows Offline. The agent and
the portal both refuse sshd, systemd-*, dbus, networking, cloudflared and the agent itself. The
agent has not yet run on a live systemd server: the Vendor's first use is its check.

Pages `/servers`, `/servers/:id`, `/claude`; jobs `server.expire` and `server.prune`; tables
`server_hosts`, `server_history`, `server_tasks`.
