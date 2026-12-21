---
title: "The visual laws: one checked list, and machine checks that catch them"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit]
---

# The visual laws: one checked list, and machine checks that catch them

**Changed.** The UI rules were rewritten into one list, `.claude/skills/ui-design-system/laws.md`
(O1-O9 the owner's taste, then navigation, density, type, colour, interaction, motion), each law
naming its check. The capture gained 16 page checks (`scripts/visual-qa/checks.mjs`,
`craftChecks`), six of which fail the run; `scripts/lib/looks.mjs` gained seven guards whose counts
only come down. owner-rules.md keeps his history; SKILL.md, design-a-screen and visual-qa point to
the laws. **Why.** Pages kept shipping faults the rules already named (the owner, 2026-12-21: "we
are not keeping up"; the review crew's faults the same day), because nothing measured them.

**Before → after.**

| | Before | After |
|---|---|---|
| Rules | spread over five files, no checks named | one list of laws, each with its check |
| Page checks | layout only (overlap, clip, taps, one word a line) | plus headings, boxes, colour, line length, fields, tabs, title, saves, glow, "free" |
| Fail the capture | `one-word-lines` | plus `too-many-tabs`, `settings-not-last`, `marked-tab-hidden`, `title-twice`, `says-free`, `glow` |
| Code guards | retired looks | plus transition all, overshoot, fading focus, blur, uppercase labels, text under 12 px, "free" labels |

**Checked.** The new checks on 12 local pages (390/1440, light/dark): 9 headings under the body
size, 10 coloured glows on dark buttons, 3 search fields that zoom a phone, "Free plan" on Status,
6 tabs on Apps, one file picker drawn bare, one empty card in a card, two big near-empty boxes, Files
in one hue. Counts pinned today: free labels 18, text under 12 px 47, uppercase labels 10, blur 4.
`pnpm verify` summary in the commit. No phone test rows: no page changed.
