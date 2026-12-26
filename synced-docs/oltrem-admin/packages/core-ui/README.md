# @oltrem/core-ui

The design kit of every client portal: a short token list as a Tailwind v4 theme, and phone-first
primitives as Preact components on native elements. One look across every client; a client's brand
comes in through its variables, never a rebuild. `@oltrem/core-ui/words` holds `MONTHS` and
`countryName`, shared by pages and Workers, and the portal's days: `portalDay` (today, or a moment's
day), `dayStart` and `dayEnd` for a query, never the UTC day; its small readers and joiners
(`plural`, `andList`, `clip`, `hoursOf`, `isEmpty`) are in `src/small.ts`, the choices of a
person's look in `src/choices.ts`, the record of them in `src/prefs.ts`. `lostPage` is the page of a record that did not open.

## Contents

| Part | Sections |
|---|---|
| [tokens](docs/tokens.md) | The tokens; motion |
| [primitives](docs/primitives.md) | The primitives; page blocks, chips and toasts, the toolbar, the classes the screens wear |
| [console-pieces](docs/console-pieces.md) | The console pieces and charts; daisyUI; the Email pieces |
| [using-it](docs/using-it.md) | Using it |
