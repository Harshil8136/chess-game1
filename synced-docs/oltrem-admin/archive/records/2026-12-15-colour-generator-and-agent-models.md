---
title: "A brand colour generator, and one file for the review agents' models"
status: record
owner: vendor
last_verified: 2026-12-15
sources: [this commit]
---

# A brand colour generator, and one file for the review agents' models

**Why.** First pieces of the portal redesign handoff (the owner, 2026-12-13: any brand colour
works with no hand-edited CSS; 2026-12-14: many Haiku, a few Sonnet, some Opus, changeable any
time), built ahead so the build threads have less to do.

**Changed.** `packages/core-ui/src/derive.ts`: `deriveTokens(seed, mode)` makes the 30
brand-dependent tokens for light, deep, dim and black from two `#rrggbb` colours, in OKLCH, on the
kit purple's lightness steps; `contrastReport` runs 18 pairs; `themeVersion` hashes the CSS.
Nothing uses it yet: theme.css, looks.ts and brand.ts keep their colours until the theme work.
`.claude/agents/models.json` holds each review agent's tier and each tier's model, with a low
budget switch; `pnpm agents:write` writes the model lines and `pnpm check:agents` refuses a line
that differs. New `ui-alignment-reviewer` (Haiku), run beside `visual-inspector` in the visual QA
loop.

**Decided.** A light brand colour is not refused: it keeps its colour and gets dark button words,
and a note says so; white words win when stepping the colour at most 8% darker is enough. The
focus ring is checked at 3:1 against the page and the surface, where it is drawn (2 px outside
its element); against the button colour it cannot reach 3:1 in the dark styles. Model lines use
the aliases; a full model id can pin one version in `models.json`.

**Checked.** 35 tests for the generator, including the kit purple against today's theme.css in
light and deep, 24 seeds round the wheel and at the extremes in all four modes, and no purple left
under the orange seed; three tests for the models check. The living documents' total rose 2 KB,
with the owner's yes.
