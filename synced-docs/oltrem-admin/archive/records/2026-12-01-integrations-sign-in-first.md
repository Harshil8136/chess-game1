---
title: "Integrations: sign-in first, and why it was hidden"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [this commit; the live portal's settings and the relay's secret names, read 2026-12-01]
---

# Integrations: sign-in first, and why it was hidden

**Why.** The owner saw no sign-in buttons on his live portal. Checked 2026-12-01: the portal ran
the latest kit and named the sign-in service, but the service had no Slack, Google or Airtable app
behind it, so every client got key boxes (by design, d9a5fff). The Vendor's checklist that fixes it
sat folded at the foot of Apps once PostHog (no setup) was ready.

**Changed.** The Vendor sees "Sign-in buttons are off for N apps" at the top of Apps, naming them,
with a way to the checklist, which stays open while any app is not ready. Cloudflare Web Analytics'
key step opens Cloudflare's token form with its three read permissions already ticked.

**Then (batch 2, the owner: "not at all modern, smooth and good looking").** Every sign-in
window opens on the portal and the app joined by a moving line in the app's colour, "Connect X in
one press", three promises (you sign in on X's own page and the portal never sees your password;
what it may read or post; it stays connected and disconnects any time), and "Use a key instead"
as a small link under them. The app's own button stays in the window's foot.

**Then (batch 3): Continue with Resend.** Resend signs in with no app to register: the relay
serves its client document and asks full access (domains and delivery reports, not only sends).
Back from Resend, the tokens go on the company's Resend service in place of a key and Email
settings asks only the address. The registry renews the 15-minute token before each use with the
public client id. Mail's key boxes are no longer password boxes. The relay must be deployed again
to know Resend.

**Audit: the quickest way each integration offers today.**

| Integration | Quickest way | Waiting on |
|---|---|---|
| Slack, Discord, Google Sheets | one press (relay) | Vendor's one-time app |
| Google Analytics, Supabase, Airtable | one press (relay) | Vendor's one-time app |
| PostHog | one press, no app | nothing |
| Resend | one press, no app (batch 3) | |
| Cloudflare Web Analytics | one press, no app (batch 5), or a ready-made token form | |
| Teams, Google Chat, Zapier, Make, n8n | paste a link (no sign-in exists) | |
| Plausible, Umami, Fathom, Matomo | a key, link to the key page | no sign-in offered |
| Turso, Neon, Upstash, storage, other email | a key, link to the key page | sign-in for approved partners only |

**Then (batch 4): the owner's design for the window, and setup made optional.** One quiet
surface 440 px wide, title and close only; two matched tiles joined by a hairline a light runs
along; heading and one line under it; three pills (Official sign-in, the access, Stays connected)
that open the three promises; the key at the foot's left end, Cancel, one solid button with the
logo in one colour. The Vendor's warning is gone: the checklist reads "Optional" and stays folded.

**Then (batch 5): Continue with Cloudflare.** Cloudflare Web Analytics signs in to Cloudflare's own
MCP server with the relay's client document, so the Vendor registers nothing and makes nothing
public. The portal lists each account's sites, and asks every question through the server's
`execute` tool as one call built from data. The relay must be deployed again to know Cloudflare.

**Checked.** `pnpm verify` (summary in the commit); phone tests P1150-P1158.
