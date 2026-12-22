---
title: "@oltrem/screens: The stylesheet and the script; Not here yet; Tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src; packages/screens/test; templates/client/test/screens.test.ts]
---

# @oltrem/screens: The stylesheet and the script; Not here yet; Tests

> Part of [the @oltrem/screens README](../README.md).

## The stylesheet and the script

| File | What it is |
|---|---|
| `/ui/app.css` | The one stylesheet, compiled by Tailwind from `@oltrem/core-ui`'s theme and the classes of the pages, primitives and every module's `src/*.tsx`, under the size `test/css.test.ts` allows. A colour with an opacity (`bg-primary/10`) is written once, as its `color-mix()` |
| `/ui/app.js` | The orb's engine and the frame's script (`src/client/frame.js`), shrunk by esbuild; the build checks each part still compiles |
| `/ui/files.js`, `/ui/brand.css`, `crm.css`, `logs.css`, `up.css`, `mail.css`, `compose.css` (`ui-cx`, before `mail`) | Page-only: `files.js` where an upload shows, `crm-add.js` on the CRM’s add and import, `crm-fields.js` on Fields, `crm-mention.js` in a note, `date.js` (the calendar) on a page with a date field (`PAGE_SCRIPTS`); each sheet (`scripts/sheets.mjs`) holds classes only some pages use, linked where the HTML names one, added by the frame on a swap |
| `/ui/replay.js` | The recording player (`src/client/replay.js`): rrweb's Replayer (MIT, its notice at the top) bundled alone, fetched when Play is pressed |
| `/ui/inter.woff2` | Inter Variable, Latin letters only (SIL Open Font License 1.1, its notice in the generated file), from `@fontsource-variable/inter` at build time, its `@font-face` at the top of the stylesheet, preloaded under `APP_FONT_VERSION`, `font-display: swap`; a brand font comes first |
| `/ui/figtree.woff2` | Figtree (the same licence), Ask AI's own letters: its `@font-face` is in `ai-panel.css`, so only a browser that opened the panel fetches it |
| `/theme/<v>.css` | The portal's theme file (feature hues, charts, dim and black dark styles), public, `immutable` for a year; an unknown `v` gets the current file uncached. The head keeps about 1 KB of core variables inline |
| `/ui/mark/:file` | The icon, named by its contents, kept for good, with its own type and `nosniff`; anything else is 404 |

**Served by the Worker, never as static assets.** They are strings in `src/generated/assets.ts`,
served by `publicRoutes` before the door, cached for good under the version every page links
(`src/generated/versions.ts`), `no-cache` without it. A Worker with static assets runs behind
Cloudflare's asset router, which does not hand it the Access sign-in, so every page would refuse
everyone with `KIT-E-0401`; `oltrem deploy` and `oltrem upgrade` take an `assets` line out, and the
deploy refuses any other. After changing a class or the script, run `pnpm ui:build`; a test fails
while a committed file differs from the build. Never edit the generated files (R-06).

## Not here yet

- **Other forms**: profiles, a setting that is not text, a number or a switch, a provider's
  delivery-report address and the client's own definitions are API only.
- **The kit's pages from manifests**: a module's pages mount from its manifest; the kit's first
  pages are still the fixed list in `src/layout.tsx`.
- **Astro**: the plan names it; these are Preact components with no second build.
- **Spanish**: English only until the i18n fields exist.

## Tests

`test/`, one file per subject, named by what it holds (the stylesheet, the frame script, a
module's pages, first run, people and access, the sidebar and room). The
client template's `test/screens.test.ts` runs the journeys inside the Workers runtime: first run,
people and access, a provider, an alert, and the queries each page may use; each journey's steps
are its test's own names.
