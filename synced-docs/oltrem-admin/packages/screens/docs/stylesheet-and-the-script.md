---
title: "@oltrem/screens: The stylesheet and the script; Not here yet"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src; packages/screens/test; templates/client/test/screens.test.ts]
---

# @oltrem/screens: The stylesheet and the script; Not here yet

> Part of [the @oltrem/screens README](../README.md).

## The stylesheet and the script

| File | What it is |
|---|---|
| `/ui/app.css` | The one stylesheet, compiled by Tailwind from `@oltrem/core-ui`'s theme and the classes of the pages, primitives and every module's `src/*.tsx`, under the size `test/css.test.ts` allows. |
| `/ui/app.js` | The orb's engine and the frame's script (`src/client/frame.js`), shrunk by esbuild |
| The other scripts and sheets | Page-only. **A new script** is a file in `src/client/` no other one imports; the page writes `src="/ui/<name>.js"`. **A new sheet** is a line in `scripts/page-sheets.mjs`: its classes, taken by no other, linked where the HTML names one. Then its budget (`config/size-budget.json`) and `pnpm ui:build` |
| `/ui/seen.js` | Keeps, as attributes, what the sheets ask of the whole page: the build (`scripts/seen.mjs`) rewrites `:root:has(.x)`, which costs a restyle of the page at every small change. Measuring right after a change: `oltremSeen()` first. After a `:has()`, name the last part, not `> *` |
| `/ui/replay.js` | The recording player (`src/client/replay.js`): rrweb's Replayer (MIT, its notice at the top) bundled alone, fetched when Play is pressed |
| `/ui/inter.woff2` | Inter Variable, Latin letters only (SIL Open Font License 1.1, its notice in the generated file), from `@fontsource-variable/inter` at build time, its `@font-face` at the top of the stylesheet, preloaded; a brand font comes first |
| `/ui/figtree.woff2` | Figtree (the same licence), Ask AI's own letters: its `@font-face` is in `ai-panel.css`, so only a browser that opened the panel fetches it |
| `/theme/<v>.css` | The portal's theme file (feature hues, charts, dim and black dark styles), public, `immutable` for a year; an unknown `v` gets the current file uncached. The head keeps about 1 KB of core variables inline |
| `/ui/mark/:file` | The icon, named by its contents, kept for good, with its own type and `nosniff`; anything else is 404 |

**Served by the Worker, never as static assets.** They are strings in `src/generated/assets.ts`,
served by `publicRoutes` before the door and cached for good under the version (`versions.ts`)
the build and the layout write into each address. Behind Cloudflare's
asset router the Access sign-in is not handed on, so every page would refuse everyone with
`KIT-E-0401`; `oltrem deploy` and `oltrem upgrade` take an `assets` line out, and the
deploy refuses any other. After changing a class or the script, run `pnpm ui:build`; a test fails
while a committed file differs from the build. Never edit the generated files (R-06).

## Not here yet

- **Other forms**: profiles, a setting that is not text, a number or a switch, a provider's
  delivery-report address and the client's own definitions are API only.
- **The kit's pages from manifests**: a module's pages mount from its manifest; the kit's first
  pages are still the fixed list in `src/layout.tsx`.
- **Spanish**: English only until the i18n fields exist.
