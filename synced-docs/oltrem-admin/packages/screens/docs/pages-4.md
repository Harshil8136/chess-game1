---
title: "@oltrem/screens: the pages, settings, alerts, audit log"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/forms.tsx, marks.tsx, alerts.tsx, audit-log.tsx, audit-words.ts]
---

# @oltrem/screens: the pages, settings, alerts, audit log

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

| Path | Shows | Reads |
| --- | --- | --- |
| `/settings?show=changed&q=` | Only what is company-wide: **Name and icon**, **Colours for everyone**, the Settings module's rows and Security, then **Each section's settings** (a row per section tab the person may open, with its count); every other setting is on its section's tab. Figures at the top; sections with icon, colour and counts, a list down the left on a wide screen and chips on a phone; All, Changed chips and search. Each row: title, line, a control of its type; one Save bar with Discard once anything changed; a changed row marked on its edge with its default, last change and Reset to default. Only rows the person may change, and a count of the rest; the Vendor also sees keys. Settings sharing a name (currencies, time zones) get one form setting them all. **Colours for everyone** (whoever may change `settings.look`): 24 palettes, 7 backgrounds and 4 icon styles as tiles. **Name and icon** (an Owner, the Vendor): the name (40 letters, empty for the client file's) and the tile: Initials, 32 icons (`MARK_ICONS`) or Picture, which the script draws at 128 px as WebP; `pictureOf` takes WebP, PNG or JPEG by its bytes up to `MARK_BYTES` (48 KB), kept in the bucket by its SHA-256 prefix as `picture:<file>`; saved as `settings.portal_name` and `settings.portal_mark` | `/api/settings/values` |
| `/alerts` | Open alerts with their email's fate and who is on each, then recently resolved | `/api/alerts/items` |
| `/audit?q=&range=&who=&module=&outcome=&actor=&target=&day=&ip=&asn=&key=&session=&signal=&before=` | Search, Export; chips for When (24 hours to 90 days, 30 default), who, result and section; a line of counts and the seal; signals as tappable counts; from 7 days, a strip of a column a day (`day=`). One table, a band a day (viewer's clock, kept in view on a phone): time, a result dot and code, initials, a sentence, its section; repeats folded. A run of one caller's reads is one row. A row opens to why refused (the code in words) and What changed, then who and where, Show all beside each, ids folded. Tamper check, Export: pop-ups. With `target=` (a record's History), its name and each change first. Else one's own or a managed section's rows. A filter not in the API's shape is dropped | `/api/audit/entries` with `since` (or a day's `since` and `until`), `count=1`, `offset`, `countSince`; `seals` |
