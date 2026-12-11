---
title: "Servers and Claude Code sessions, run from the portal"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [the commit that adds modules/server]
---

# Servers and Claude Code sessions, run from the portal

**Changed.** A new add-on, `@oltrem/server` (off at first), connects any Linux server with
systemd through a small agent that calls out to the portal over HTTPS: no tunnel, no open port, no
SSH. The portal shows each server's state, starts, stops or restarts the services an admin chose
to watch, and runs Claude Code Remote Control sessions on those servers (start, stop, new in a
folder, remove), with Open in Claude to give them work in Claude's own app. Four permissions, all
at the Vendor floor. **Why.** The owner's ask of 11 Dec: Server in the sidebar, any VPS anywhere,
and Claude sessions managed from the portal, on a zero budget.

**Before → after.**

| | Before | After |
|---|---|---|
| A server | Not in Oltrem at all | Connected with one pasted line, or in the provider's user data box |
| Claude Code | Started on the server by hand | Started, stopped and listed from the Claude page |
| Cost | n/a | Nothing: no paid key, no Claude login in the portal, which never types into Claude |

**Choices.** The owner picked a new module over embedding the hotel's console (R-03), and no paid
key: an Anthropic API key may come later only as an optional extra. The agent refuses sshd,
systemd-*, dbus, networking, cloudflared and itself whatever the portal says; the portal keeps
codes and tokens as SHA-256 only, and the token never appears on a command line on the server.
Claude sessions run under a systemd unit, outside any login session, so a server's idle rules do
not end them.

**Checked.** Module tests, typecheck, lint, format and `pnpm verify` (summary in the commit); the
installer, agent and session scripts pass `dash -n`. Not checked: a run on a live server; phone
tests P1800-P1804.
