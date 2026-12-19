---
title: "@oltrem/core-ui: the tokens"
status: living
owner: vendor
last_verified: 2026-12-15
sources: [packages/core-ui/src/theme.css, ink.ts, derive.ts, theme-css.ts]
---

# @oltrem/core-ui: the tokens

> Part of [the @oltrem/core-ui README](../README.md).

## The tokens

`src/theme.css` is the vocabulary. Tailwind's default palette, type scale, radii and shadows
are reset (`bg-blue-500` does not exist; tested).

| Group | Names |
|---|---|
| Colours | `bg`, `surface`, `surface-raised`, `border`, `fg`, `fg-muted`, `primary`, `accent`, `ok`, `attention`, `danger`, `info`, `focus`, each with a `-fg`; `fill`, `fill-fg` (main button, switch on, count); `field` |
| Brand | `--brand-radius`, `--brand-font`; the colours come from the seed (below) |
| Spacing | 4 px scale, plus `gutter` 16, `row-h` 44, `row-h-form` 56, `touch` 44 |
| Radius | `sm` 4, `md` the brand radius (12), `lg` 16, `full` |
| Type | `xs` 12/16 to `2xl` 24/32; weights 400, 500, 600; `tabular-nums` for data |
| Shadows, motion | `sm`, `md`; `fast` 120 ms, `base` 200 ms, one `ease-out` |
| Group colours | `--ui-hue-blue`, `green`, `amber`, `rose`, `cyan`, `violet`, `teal`, `slate`, 3:1 in every mode; `data-hue` sets an element's `--hue` |
| Surfaces | `ui-canvas` (the page), `ui-glass` (a bar), `ui-page` (the content a page change moves, a size container for `@xl:`; full width, gutter 16, 24 (1024 px), 32 px (1536 px); `data-kind` form 64 rem, door 40 rem), `ui-head` (`-row`, `-text`, `-tools`, `-tile`, `-set`), `ui-crumbs`. Below 1024 px a `data-bar` head drops its tile and line under `ui-phone-bar` |
| The frame | `ui-frame` (`data-side` open or closed), `ui-side` (`-head`, `-search`, `-nav`, `-group`, `-row`, `-foot`, `-me`, `-menu`, `-tip`), `ui-side-drawer`, `ui-wait`, `ui-orb`; 18 px icons, a 64 px rail when closed |

**Colours from a seed.** `deriveTokens(seed, mode)` (`src/derive.ts`) is the one path that writes
colour tokens: light, `deep`, `dim`, `black` from two colours. The
region of `theme.css` between `generated:theme` markers is `KIT_SEED`'s (Harbor) output, written by
`scripts/gen-theme.mjs`; never edit it. `buildThemeCss` (`src/theme-css.ts`)
makes a portal's file, `/theme/<v>.css` (immutable; `v` is 12 hex of its SHA-256): feature hues
(`data-mod`), charts, radius, rows, and `dim`/`black` as `html[data-dark]` overrides. Rows are 37 px balanced (the base), 40 roomy, 34 compact. Greys default to `none`; Deep is graphite. Status colours (`ok`, `attention`, `danger`,
`info`, with `-fg`, `-ink`) and hues are derived: 3:1 on every surface, `-ink` 4.5:1.
`palettes.ts`: a `palettes.json` palette to a seed, with its ratios; `logo-colours.ts`: a client's colours from its PNG mark.

Light and dark share names; dark follows `prefers-color-scheme` unless `<html data-theme>` says
otherwise. Every text-on-colour pair reads at 4.5:1 in both (tested). Dialogs, popovers, toasts use
the top layer; only the frame has a z-index.

**Motion.** Pages swap at once, with no fade (only the marked tab or section glides on a `ui-mark`);
nothing slides in by itself; no `backdrop-filter`. Groups fold through a `0fr`
grid track, drawers slide, a dialog grows in from 96% and rises 10 px (`@starting-style`), folds
drop in (`ui-unfold`), buttons press to 96%. None runs under reduced motion.
