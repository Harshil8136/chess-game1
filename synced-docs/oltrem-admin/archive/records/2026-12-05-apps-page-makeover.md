---
title: 'The Apps page remade: each kind one card of even rows, one Connected list'
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/connect/src/pages.tsx, packages/core-ui/src/theme.css, packages/core-ui/src/page.tsx]
---

# The Apps page remade: each kind one card of even rows, one Connected list

**Changed.** The owner (2026-12-05), on Integrations, Apps: "each and every component, feature,
part ... is ugly and need a top to bottom makeover, its big blocks and terrible designing needs
to go completely". The page now follows the card grammar every other page uses (a grey strip
head, rows edge to edge), and says each thing once.

| Part | Before | Now |
|---|---|---|
| A kind (Chat, Calendar, ...) | a heading, a filter line, then tall tiles with a coloured band, each a block | one card: its icon, name and what it is for on the strip, its tools (Links your team made) at the right |
| An app | a tall tile: big logo, name, two lines, a full-width button | one row: logo, name, two lines at most, a small Connect, Add or Create on the right, or its state once connected |
| Connected | a board of live cards, then the same connections again under "Manage connections" | one list, the worst first, each row its state and Send test, Pause, Delete beside it |
| Times | "2026-12-05 01:49 UTC" | "2 min ago", "yesterday" (`ago`, moved to core-ui from the Users page) |
| An app's side panel, not connected | "Not connected yet." | the Not connected state |
| Anything else (a pasted webhook) | a lone tile under the last kind | its own card, last |
| The Data chip | 5 (the "Any other database" row not counted) | 6 |

At 1440 px the page with nothing connected is 1568 px tall, from 2508 px. The stylesheet is
about 2.7 KB smaller (the gallery's band, lift and board rules are gone).

```mermaid
flowchart LR
  subgraph Before
    B1[Connected board] --> B2[Manage connections, the same rows again]
    B2 --> B3[Kind heading] --> B4[Tall tiles]
  end
  subgraph Now
    N1[Connected: one list with actions] --> N2[Kind card: strip head] --> N3[Even rows]
  end
```

**Checked.** `pnpm verify` (summary in the commit). Looked at 1440 px light and dark and 390 px,
with nothing connected and with a failing chat alert, a working one and a calendar link (seeded
on this computer, then removed), and an app's side panel. Tests: the one Connected list and its
order, times in words, the side panel's state, the rows' stylesheet rules and that the old
gallery rules are gone. Not checked: a live portal (P1431-P1433).

**Left.** The team's links page (Links your team made) keeps its own list of rows.
