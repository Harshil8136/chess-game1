---
title: "Calmer colours: fields match the card, lighter shadows, soft pill pairs"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit]
---

# Calmer colours: fields match the card, lighter shadows, soft pill pairs

**Changed.** Kit-wide tokens in `theme.css`, from section 1 of the CRM review's design spec (5 Dec):
dark fields are now the card's own colour with a 3:1 outline (`--ui-line`, `border-line` on the
form primitive). Greys are calmer (chroma .003 to .010). Shadows are lighter (.04 to .10). Corners
are smaller: 6 px for controls, 8 px for cards. Labels that were uppercase are now sentence case.
The toast leaves with `--ease-out`. A soft pill (`.ui-pill`, `--ui-tint` and `--ui-ink`, a hue by
`--h` or `data-h`) is ready for the CRM's stages. **Why.** The owner called the CRM's look and
colour terrible; dark forms read as a wall of black boxes.

**Before → after.**

| | Before | After |
|---|---|---|
| Dark field | 17.5% under a 19.6% card | the card's 19%, outline 50% |
| Radius | 10 / 12 px | 6 / 8 px |
| Big shadow | .18 alpha | .10 alpha |
| Light page | 97.2% .006 | 98% .003 (the spec's 99% left cards too faint) |

**Checked.** `pnpm verify` (see the commit). Looked at a form in dark and Home in light at 1440 px
on the local portal. Phone test P1479. Not checked: a real phone, every page.
