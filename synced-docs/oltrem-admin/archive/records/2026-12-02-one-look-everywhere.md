---
title: "One look per job on every page (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [scripts/lib/looks.mjs; packages/screens/src/users.tsx; packages/screens/src/access.tsx; packages/screens/src/client/frame.js; packages/core-ui/src/page.tsx; packages/core-ui/src/theme.css; .claude/skills/ui-design-system/SKILL.md]
---

# One look per job on every page

**Changed.** The rest of the plan's batches (2 to 6), built side by side and each checked by its
own reviewer before it was merged:

| Job | Before | After |
|---|---|---|
| A role's head | a boxed row of its views | `RecordHead`, as a person's: facts in words, then record tabs |
| Narrow a list | two to five rows of chips, some in a bordered tray | the find box and one row of chips; the rest behind Filters (ChipRow `fold`), open while one is on, kept in the link |
| A state, a count | badges, pills, capsules, count bubbles | a dot and a word (`StatusPill`); a plain number; the bell keeps its corner count |
| A group | five card looks (`.ui-scard`, a hue card, alert panels, table cards) | the one card (`.ui-panel`); Pane, Card and Panel draw it |
| How much of a whole | rings, step bars, a bar per row | one meter, only where an amount matters |
| Saving | a bar in the form and a floating pill | the bar in the form, shown after a change (`data-as-saved`, frame.js) |
| What a thing is | letter squares | the section's icon or the service's logo |

Badge stays exported for Oltrem Mail only. Mail's packed pages still name the old card classes
and Compose's pill that opens, so `theme.css` keeps those rules for them (4 and 18 in
`looks.mjs`, the owner's yes on 2 Dec); they go when Mail moves to the one card. **Why.** The
owner, 2 Dec: "begin all other phases simultaneously... ENSURE that its well made and not over
complicated ui/ux wise".

**Checked.** `pnpm verify` (summary in the commit); each batch's reviewer (one look, simple,
nothing lost, security, phone and computer, tests); the touched pages at 390 and 1440 px, light
and dark, on the local portal, none wider than the screen; phone tests P197, P1190-P1197. Not
checked: a production portal.
