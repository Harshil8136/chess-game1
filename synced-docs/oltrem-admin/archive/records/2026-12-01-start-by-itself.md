---
title: "The start page starts by itself: Production with the Oltrem client portal"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the owner's ask of 2026-12-01 06:00 UTC; this commit]
---

# The start page starts by itself: Production with the Oltrem client portal

**Changed.** Opening `start-windows.cmd` (or `npm start`) starts a portal with no press. The
first time it is **Production** with the client template's own portal (Oltrem client), opened
without asking which portal when the Cloudflare login reaches it. After that, the run picked last
on the page (Local on this computer, or Production) and the portal picked last start by
themselves. The pick is kept in `.oltrem/start.json`, ignored by git, so each computer keeps its
own. **Stop** on the page, then another choice, changes it for the next start; Production pressed
on the page asks which portal, so another is one press away. Sharing on the Wi-Fi or anywhere
never starts by itself: it is always pressed. A portal the login no longer reaches is asked as
before, and the answer is kept. `oltrem live` takes `--prefer <worker>` for this.
**Why.** The owner asked that opening the start file pick Production and Oltrem client by itself.

**Before → after.** Open the start file → press Production, press Start, pick the portal. Now:
open the start file → the portal runs. Every save on Production is still real; the page says the
run started by itself and how to stop it.

**Checked.** `pnpm verify` (summary in the commit); tests for the kept choice (missing, broken,
unknown run, sharing ignored), the page starting the kept run, and the kept portal opened with no
question or else asked and kept. PC test P1171. Not checked: a real run on Windows.
