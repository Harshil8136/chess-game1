---
title: "The API keys page: counts across the top, nothing beside a short list"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/screens/src/access.tsx, packages/core-ui/src/theme.css]
---

# The API keys page: counts across the top, nothing beside a short list

**Changed.** The owner (2026-12-04), of `/access/keys` on a computer: "this is horrible ... as a
whole it needs better improvements". One key sat in a row beside a side column of two cards, and
the page below them stood empty.

| | Before | Now |
|---|---|---|
| The counts | "At a glance", five label and value rows in the side column | a card across the top: Working, Paused, Ending soon, Never used, Open to AI, each on its colour's tile (two to a row on a phone) |
| The keys | the left column, beside the side cards | the page's width |
| Connect an AI app | the side column, the address wrapping | under the keys, its own violet icon; the logos and the address beside the steps when wide |
| The line on Requests and Pause all | under the counts | left out: each key's page and the Pause all question say it |

A card that holds only facts (`RecordHead` without a title) no longer draws a second line over its
top: `.ui-who > .ui-rfacts:first-child` loses its border.

**Checked.** `pnpm verify` (summary in the commit); screenshots at 1828 px and 390 px, dark. Tests:
the tile and its count, no At a glance, the AI card after the list; the border rule. Not checked:
a live portal (P1363).
