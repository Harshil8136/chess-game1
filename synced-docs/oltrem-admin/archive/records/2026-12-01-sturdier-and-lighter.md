---
title: "Sturdier when something fails, a little lighter, and the form page in dark"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the owner's ask of 2026-12-01 05:18 UTC; three reviews (speed, silent failures, what to cut); this commit]
---

# Sturdier when something fails, a little lighter, and the form page in dark

**Changed.** When the list of switched-off parts cannot be read, nothing runs on a guess: module
hooks wait a tick, queue messages retry, a flow instance fails, due jobs wait (before, every part
ran, a switched-off one too). A storage connection that stalls gives up after 30 seconds plus a
second per 256 KiB sent, with that cause. Errors with no reporter wired (the Worker's tick and
queue, settings, audit writes after the response) reach the Worker's log. One outbox replay
sends 12 rows at most by default (it was 100, past the 50 queries an invocation may make). Place
names are formatted by one shared formatter. The page a website visitor sees after sending a form
is dark on a device set to dark. The start's checks and the install say why they could not run;
`pnpm cpu` names the request whose profile the inspector lost. The gate tests copy the kit
without local state (`.wrangler`, logs, `.dev.vars`). An unused permission table was removed.
**Why.** The owner asked what could be cut, made faster or sturdier, and for light and dark.

**Before → after.** A database blip woke switched-off parts → they wait. A stalled bucket held
the request until the platform ended it → it fails with a cause. Light and dark: the portal
already offers Light, Dark and Match device in the sidebar; the form page now follows too.

**Checked.** `pnpm verify` (summary in the commit); new tests for each behaviour; phone test
P1170. Not checked: `pnpm cpu` end to end (the inspector lost a profile on two runs). Left for a
yes: the three unused Zag widgets and their five packages; shared helpers for the 12 base64url,
11 SHA-256 and 18 email-check copies (which email rule wins); Home's Get started reads.
