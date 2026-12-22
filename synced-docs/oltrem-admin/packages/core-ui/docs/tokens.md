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
drop in (`ui-unfold`), buttons press to 97%. None runs under reduced motion.

**Motion kit** (`/ui/motion.css` and `/ui/motion.js`, linked in every page's head by `page-head.ts`, so
no page names them; rules are `ui-m-*` or `html.ui-m-on`, at rest nothing changes, all under
`no-preference`). `window.oltremMotion`: `sent`, `collapse`, `draw`, `roll`, `turn`. **Parts**: with
`data-glide` and `--vt:<name>` on what a change moves, only that glides. **To Sent**: a
submit button `class="ui-m-send"` holding `<SentLabel done="Sent">words</SentLabel>` (`.ui-m-a`,
`.ui-m-b`); a normal form post shows busy, then done on the page's new ok notice, back after 3 s; a
fetch calls `sent(btn, 'busy' | 'done' | '')`. **Delete collapse**: `data-m-collapse="li"` on a form
(`ConfirmDialog collapse="li"`), or `collapse(row, {text, commit, undo})`: the row fades and slides 8 px,
its height closes, Undo (a shrinking ring, 6 s) reopens it and the toast says "Restored"; else
`commit` posts. **Toast stack**: three shown, 0.94 and 0.88, spreads on hover or tap, swipe sideways
on a phone. **Tick**: `.ui-m-tick` with a `pathLength="1"` path, `draw(el)`. **Odometer**:
`data-m-roll="key"` on a value in `[data-live]`; changed digits turn. **Press**: any `active:scale-*`
control, 80 ms in, 160 ms out. **Part B** (2026-12-21): *segments glide*: a
chosen item that changes in `.ui-swb-seg`, `.ui-s2-seg`, `.ui-jx-seg` or `.ui-amap-opts` (in place, or on
the page that arrives with the same row) slides a `.ui-m-mark` behind the words by transform, 250 ms,
copying the item's own look; `.ui-seg` and `.ui-tabs` keep frame.js's `ui-mark`. *Odometer*: frame.js's live
swap rolls the changed digits of a `[data-live] .ui-figs dd > span` through `roll`; `data-m-roll` covers
any other polled value (wired to none yet). *Icons*: a plus inside `[aria-expanded]` or
`summary` turns 45 degrees (`.ui-m-plus`, added by the script) when open; a Copy icon becomes a check
for the `data-copied` two seconds (120 ms rotate and fade). Mouse only (`hover` and `pointer: fine`,
never reduced motion): `data-m-magnet` on the page's one primary action (4 px within 40 px) and
`data-m-spot` on a big catalogue card (a neutral `--ui-fg` 4% spotlight, `--m-x`, `--m-y`). A phone's
44 px filter (`.ui-s2-fq`, `.ui-swb-bar .ui-swb-flt`) opens by a clip-path reveal out of the icon. The
slide direction (`data-dir`) was removed on 2026-12-07 and stays removed.
