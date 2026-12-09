---
title: "Manufacturing as an add-on"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Manufacturing as an add-on

**Changed.** The Manufacturing line details moved out of the quotes into `@oltrem/manufacturing`, an
add-on with no routes, tables or capabilities. A module may offer sets of line details
(`lineDetails` in `defineModule`); a page reads those of the mounted modules from
`ctx.lineDetails()`, and the quote settings list them after Services and Products.
**Why.** A client's own feature should be one module that is ticked off or removed, not code in the
generic quotes.

| Part | Before | Now |
|---|---|---|
| Preset list | `DETAIL_PRESETS` held three sets | two generic sets; modules add theirs |
| Manufacturing | in core-module | `createManufacturing()`, mounted like any add-on |
| Not built in | button always there | no button; saved quotes keep their fields |

```mermaid
flowchart LR
  M[manufacturing add-on] -->|lineDetails| S[screens: mounted modules]
  S -->|ctx.lineDetails| Q[quote settings]
  G[DETAIL_PRESETS: Services, Products] --> Q
```

**Ticked.** A portal with no stored add-on choice is built with every add-on, so it gets this one.
A portal whose Vendor saved a list does not, until it is ticked on the Parts page. Same id, intent
and fields as before.
**Checked.** Suites of core-module, screens, quotes, manufacturing, cli and the client template; no
`pnpm verify` yet; phone tests not run.
