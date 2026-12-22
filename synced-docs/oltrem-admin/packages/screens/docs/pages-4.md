---
title: "@oltrem/screens: the pages, settings, alerts, audit log"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/forms.tsx, marks.tsx, alerts.tsx, audit-route.tsx, audit-day.tsx, audit-words.ts]
---

# @oltrem/screens: the pages, settings, alerts, audit log

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

| Path | Shows | Reads |
| --- | --- | --- |
| `/settings?show=changed&q=` | Only what is company-wide: **Name and icon**, the Settings module's rows and Security, then **Each section's settings** (a row per section tab the person may open, with its count); every other setting is on its section's tab. Figures at the top; sections with icon, colour and counts; All, Changed chips and search. Each row: title, line, a control of its type; one Save bar with Discard; a changed row shows its default, last change and Reset to default. Only rows the person may change, and a count of the rest; the Vendor also sees keys. Settings sharing a name get one form setting them all. **Name and icon** (an Owner, the Vendor): the name (40 letters, empty for the client file's) and the tile: Initials, 32 icons or Picture, drawn at 128 px as WebP; `pictureOf` takes WebP, PNG or JPEG up to 48 KB, kept in the bucket as `picture:<file>`; saved as `settings.portal_name` and `settings.portal_mark` | `/api/settings/values` |
| `/alerts` | Open alerts with their email's fate and who is on each, then recently resolved | `/api/alerts/items` |
| `/audit?day=&hours=&range=&q=&who=&signal=&module=&actor=&target=&ip=&asn=&key=&session=&before=` | A day (today) or 7 to 90 days in the portal's zone: a map with a line an actor, a dot 20 minutes or a day; press a line or an hour, or drag, to narrow. Chips count by kind. One person's work on one record within 30 minutes is one line; pages only opened come last. Refused and Failed open the error with its fix. "Nothing altered": the seals. Without the whole log: one's own rows and managed sections', no map | `/api/audit/map`, `entries` (`mine`, `section`), `seals` |
| `/audit/e/<number>` | One entry: old and new values, what the same sign-in did around it, where from. Put back sets a setting's old value with one's own rights, only while nothing changed it since | `/api/audit/entry`, `PUT /api/settings/values/:key` |
