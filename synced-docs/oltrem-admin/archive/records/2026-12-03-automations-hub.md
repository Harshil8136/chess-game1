---
title: "Automations: an integration hub, other apps in and out"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/automations/src/incoming.ts, modules/automations/src/automations.ts, modules/automations/src/actions.ts, modules/automations/src/pages.tsx, modules/developer/src/webhooks.ts, modules/connect/src/oneclick.ts, modules/automations/migrations/0110_automations_incoming.sql]
---

# Automations: an integration hub, other apps in and out

**Changed.** An automation can now be started by another app and can post to other apps.

- **In:** each automation gets its own webhook URL (`/hooks/automations/<token>`, migration
  `0110`), with an optional signature check as Standard Webhooks, Stripe, GitHub or Shopify sign.
  A call is run once per sender id (taken only from what the signature covers), within 60 an
  hour, answered 202 and run after the answer. The last call's field paths are offered for the
  texts, and each run keeps what came in (16 KB, managers only, 30 days) for **Replay**.
- **Out:** two actions, `chat` (Slack, Teams, Discord, Google Chat) and `webhook` (Zapier, Make,
  n8n, any URL), post through the Developer module's connections with `webhooks.post`, once per
  run key. A connection is never filled from a call and is checked again at each run.
- **Pages:** `/automations/new` replaces the dialogs, with When and Then cards (app logos) that
  land on the next step; a chat app with no channel offers **Continue with Slack** (or Discord),
  which comes back to the automation with the channel chosen (`then`). The page of one
  automation shows the webhook URL to copy, **New webhook URL**, and each call's data.
- The privacy search finds what other apps sent about a person.

**Why.** The owner, 2 December: automations as an integration hub, "made well and secured, easy
to use", with OAuth set-up and logos; then "other modern architectural approaches".

**Before → after.** Automations ran only on the portal's own events or a schedule, and acted only
inside the portal (email, alert, task, announcement) → any app can start one through a signed
URL, and one can post to the company's chat channels and automation apps.

**Checked.** automations (30), developer (22), connect (32 and 25) and the client template's
screens tests; security, data, phone and wording reviews, their findings fixed (signed ids only,
the hour limit in the claim, no filled connections, bounded prune, stuck runs freed, the
privacy search, 44 px targets, anchors); `pnpm verify`. Not checked: a real Stripe, GitHub or
Shopify call against a live portal (owed as P1298 and P1299).
