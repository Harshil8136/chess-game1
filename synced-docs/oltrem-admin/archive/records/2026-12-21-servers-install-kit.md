---
title: "Servers: install without sudo, and removal from either end"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [modules/server]
---

# Servers: install without sudo, and removal from either end

**Changed.** The agent (1.1.0) installs without sudo, as a user service or a crontab loop, and the
portal shows which. A removed server's agent is told `uninstall`; the new `leave` hook removes a
server uninstalled on its side. **Why.** Not every server gives sudo, and a removed agent was left
asking for ever.
**Before → after.** Root only → root or a plain user. Removal burned the token → its hash is kept
until the prune job, to say `uninstall`.
**Checked.** The server tests; the scripts with `sh -n`; the no-sudo paths run here with a stand-in
portal, crontab and systemd. Phone tests P3041-P3044 owed; not run on a real systemd server.
