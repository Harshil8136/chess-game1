---
title: "@oltrem/connect: the page, logos, logging, tables, errors, tests"
status: living
owner: vendor
last_verified: 2027-01-02
sources: [modules/connect/src/pages.tsx, apps-set-up.tsx, apps-list.ts, brands.ts, module.ts, links.ts]
---

# @oltrem/connect: the page, logos, logging, tables, errors, tests

> Part of [the @oltrem/connect README](../README.md).

## The page

A service connects in the panel beside Add a service (`/providers?view=browse`), at an address of
its own; without Integrations, in the same panel alone. Connected lists what fails first, then
what waits, then what works.

| Path | Shows |
|---|---|
| `/connect?view=apps` | Connected: each chat, automation, calendar and sheet link, Send test, Pause, Delete. A plain `/connect` goes to Add a service |
| `/connect/apps/<app>` | One app's panel (`apps-set-up.tsx`): a chat, a flow or any other app by its link and the events; a calendar; a sheet. "Continue with <app>" first where one-click is set, `?key=1` the other way |
| `/connect/analytics/new/<app>` | An analytics app's: a refused key comes back with what was typed, never the key |
| `/connect/analytics/<id>` | Goes to that app's Settings in Analytics; without Analytics, its card alone |
| `/connect/links` | Everyone's 200 most recent links (`connect.links.manage`): whose, health, Delete |
| `/connect/back` | One-click's way back: to the app's panel, the new sheet, or why nothing was made; for Supabase a project to pick; for both data services "Connect …?"; an analytics app asks which site only when there is a choice |

## The logos

The real logos, drawn by core-ui's `ServiceLogo` from its one list of services
(`service-logo.tsx`; files in `packages/screens/logos/`, each with its source in `brand-marks.json`).
A new service needs its file and both lines.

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
