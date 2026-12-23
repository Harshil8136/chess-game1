---
title: "@oltrem/connect: the page, logos, logging, tables, errors, tests"
status: living
owner: vendor
last_verified: 2026-11-28
sources: [modules/connect/src/pages.tsx, brands.ts, module.ts, links.ts]
---

# @oltrem/connect: the page, logos, logging, tables, errors, tests

> Part of [the @oltrem/connect README](../README.md).

## The page

Every Connect is a pop-up on `/connect`, never a page of its own. The find box hides the cards that
do not match and offers Any other app if none does. Connected lists what fails first, then what
waits, then what works; a tile's name opens its side panel.

| Path | Shows |
|---|---|
| `/connect` | The find box, the kinds with counts, Connected, the cards by kind, "Any other app" |
| `?show=chat` | Four chat cards: "Continue with Slack" when one-click is set, else the steps and the link; "Connect and send a test" |
| `?show=calendar` | Google, Apple, Outlook, "Another calendar app"; once made, the button that adds it and the link to copy |
| `?show=sheets` | Google Sheets and Excel: lists, forms and invoices, then "Create the sheet in Google" or "Create the link"; the `=IMPORTDATA("…")` cell or the Excel steps |
| `?show=automate` | Zapier, Make, n8n, "Any other app" |
| `?show=data` | The data services (kind `data`), each a pop-up posted to `/data/connect/<id>` ("Continue with Supabase" or Airtable first where the relay is set), or its connection's page; "Any other database" posted to `/data/connect`. A refused key answers with the data part's page and what was typed |
| `?show=analytics` | The seven analytics apps, greyed without `connect.analytics.manage`, absent where the part is not mounted |
| `/connect/analytics/new/<app>` | What the pop-up posts to, also a page: steps, name and fields; PostHog and Google start with "Continue with <app>". A refused key reopens the pop-up with what was typed, never the key |
| `/connect/analytics/<id>` | What it reads, the last check, the last 7 days; Change the key, Check now, Open in <app>, Disconnect, Full view on Reports; a sign-in app adds Reconnect |
| `/connect/links` | Everyone's links for `connect.links.manage`: the 200 most recently used, whose, health, Delete (asked first); linked as "Links your team made" |
| `/connect/back` | One-click's way back: to the row made, the new sheet, or why nothing was made; for Supabase "Pick a Supabase project" or "Connect <project>?", for Airtable "Connect Airtable?"; `?confirm=1&p=<app>` lists the analytics sites to connect |

## The logos

The real logos in their own colours, drawn by core-ui's `ServiceLogo` from its one list of services
(`service-logo.tsx`; files in `packages/screens/logos/`, each with its source in `brand-marks.json`).
A new service needs its file, that row and its line in the list.

## Logging, tables, personal data, errors

- **Audit.** Each read of a calendar or sheet link is `connect.received` (through `onHook`): the
  link's id, name, owner, events or rows sent, caller's address and bytes; never the address. Page
  changes go through `onChange`.
- **Add a service.** `GET /apps` lists the apps this part connects, with what each does, for the one
  search on Integrations; the page draws them beside the providers and the data services.
- **Table.** Migration `0073_connect.sql`: `connect_links` (company, person, kind, source, name,
  secret's hash, made, last read), indexed by hash and person. No secret is kept. `0111` adds
  `sealed`: a Google Calendar sync's tokens and calendar id under the KEK, NULL on a link.
- **Personal data** (`personal`): each link's kind, name, made and last read.
- **Errors.** None of its own: a kind or source the person may not make is `KIT-E-0422`, a sheet
  without `connect.share` `KIT-E-0403`, another's link `KIT-E-0404`, too many reads `KIT-E-0429`.

## Not built yet

- Sign in for Plausible, Umami, Cloudflare, Matomo and Fathom (none offers it to an app).
- One-click for Teams, Google Chat, Excel, Zapier and Make.
- Calendar items beyond bookings, shifts, time off and tasks.
- Naming a Google Sheet's account before its link is written.
