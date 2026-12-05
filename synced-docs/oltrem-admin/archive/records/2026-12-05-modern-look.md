---
title: "The modern look: a quiet frame, colour kept for data"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit]
---

# The modern look: a quiet frame, colour kept for data

**Why.** The owner, 5 Dec: the CRM "looks like from 1990s"; research the top CRMs and apply them.
The CRM review's study of 13 CRMs and the Linear, Notion and Airtable references (awesome-design-md)
agree: the frame is quiet and grey, colour sits on data (stages, avatars, charts), one accent, no
tinted bands, thin hairlines, square ticks, dense rows. Mocked first on the real pages
(`/mnt/project-files/oltrem/crm-modern/`), then built in the kit by replacing rules.

**Changed (`theme.css`, one primitive).**

| | Before | After |
|---|---|---|
| Page (light) | 98% grey | white |
| Sidebar | white, icons in group colours, tinted active row with an edge marker, coloured group dots | faint grey, icons in the row's grey, active row on a 7% ink fill, no marker or dots |
| Head | section tile, hue wash in the band | title only, page colour |
| Tabs | upright lines between, hue tint and hue underline | no lines, ink words and ink underline |
| Card head | grey strip, hairline, icon tile | on the card, no strip, no tile |
| Table | grey head band, a rule after the name | head on the card, no rule; 40 px rows where a mouse points |
| Chips | picked one in the section's hue | picked one on the 7% ink fill, muted words otherwise |
| Ticks | round | square |

Stylesheet 2.2 KB smaller. Dialogs take `setup`: an amber head for changing how a section works.
axe-core (dev tool) runs on real pages; CRM lists and Home: clean at 390/1440, light and dark. **Left to the CRM thread:** one toolbar row, a list card head with the
count, the Get started line, `setup` on Add field and stages.

**Checked.** `pnpm verify` (see the commit). Contacts, a deal, Home and Tasks at 1440 px light and
dark and 390 px on the local portal. Phone tests P1511-P1513. Not checked: a real phone, Mail.
