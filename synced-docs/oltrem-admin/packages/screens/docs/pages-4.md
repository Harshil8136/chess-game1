---
title: "@oltrem/screens: the pages, settings, alerts, audit log"
status: living
owner: vendor
last_verified: 2026-12-31
sources: [packages/screens/src/forms.tsx, marks.tsx, alerts.tsx, audit-route.tsx, audit-model.ts, audit-words.ts]
---

# @oltrem/screens: the pages, settings, alerts, audit log

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

| Path | Shows | Reads |
| --- | --- | --- |
| `/settings?show=changed&q=` | Only what is company-wide: **Name and icon**, the Settings module's rows and Security, then **Each section's settings** (a row per section tab the person may open, with its count); every other setting is on its section's tab. Figures at the top; sections with icon, colour and counts; All, Changed chips and search. Each row: title, line, a control of its type; one Save bar with Discard; a changed row shows its default, last change and Reset to default. Only rows the person may change, and a count of the rest; the Vendor also sees keys. Settings sharing a name get one form setting them all. **Name and icon** (an Owner, the Vendor): the name (40 letters, empty for the client file's) and the tile: Initials, 32 icons or Picture, drawn at 128 px as WebP; `pictureOf` takes WebP, PNG or JPEG up to 48 KB, kept in the bucket as `picture:<file>`; saved as `settings.portal_name` and `settings.portal_mark` | `/api/settings/values` |
| `/alerts` | Open alerts with their email's fate and who is on each, then recently resolved | `/api/alerts/items` |
| `/audit?range=&day=&hours=&q=&who=&signal=&module=&actor=&target=&ip=&entry=` | Entries, filters, seals, one record’s history; from `GET /audit/model`, in three ways (`audit-*.js`). Only the bare answer is kept. Without the whole log: own and managed rows | `/api/audit/entries` (`mine`, `section`), `map?tape=1`, `seals` |
| `/audit/e/<number>` | One entry: old and new values, what its sign-in did around it, where from. Put back sets a setting's old value with one's own rights, while unchanged since | `/api/audit/entry`, `PUT /api/settings/values/:key` |
