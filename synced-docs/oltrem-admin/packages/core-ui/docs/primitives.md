---
title: "@oltrem/core-ui: the primitives"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/core-ui/src/primitives, page.tsx, theme.css]
---

# @oltrem/core-ui: the primitives

> Part of [the @oltrem/core-ui README](../README.md).

## The primitives

Native elements, rendered on the server, a script only where the browser has no behaviour. None
emits a `style` attribute, so the hash-based CSP holds; a test renders each and checks.

| Primitive | Built on | Rule it keeps |
|---|---|---|
| `BrandButton` | `<button>`, or `<a>` with `href` | Connects an app: 44 px, its mark on a white tile, "Continue with <app>", the brand as tint and glow; `google` follows Google's own rules. Never beside a key box |
| `Button`, `IconButton`, `LinkButton` | `<button>`; `<a>` for a page's tools | Four looks; heights 40/44 (mouse/finger), `chip` 32/36 beside a heading; 14 px medium; flat fill, no shadow; never a fixed width; an icon button refuses an empty label |
| `TextLink`, `TEXT_LINK` | `<a>` inside text or a notice | One look for a link in text (`font-medium text-primary underline`); a row's link and a button are other jobs |
| `ChipRow`, `CommandRow` | `<nav>` in the `.ui-chip-row` scroller | Every option visible, the current marked, `count` as a number, `title` naming a logo-only chip; filters a tray from 640 px; commands are quiet bordered buttons, never chips, destructive last and red. The scroller reaches into the gutter, so it needs a parent with the gutter's padding |
| `ChoiceChips`, `CheckChips` | `<fieldset>` of radios or checkboxes in chips | Every option visible, posts without a script; a ticked check posts `name-value` as `1` |
| `PeoplePicker` | `CheckChips` of people (`PickPerson`) | The one people picker; a find box past 12 |
| `Input`, `Textarea`, `Select`, `Switch`, `Checkbox`, `Radio` | The native controls (daisyUI's `toggle`, `checkbox`, `radio`, `input`) | One column; 44 px with 16 px text under a finger (no phone zoom), 40/14 under a mouse; a date `Input` becomes the frame's date box (calendar, typed days); an `Input` with a datalist shows its words in the kit's list; a `Select` opens the kit's tinted list where the browser allows, `hue` gives a row a dot |
| `ViewMenu` | `details.ui-menu` in the page head, drawn by Frame when a `Table` has `view` | Show as, Rows, Columns; `Table as="list"` is the row list; picks go to `data-prefs-set` (views, density) |
| `Dropdown` | `details.ui-drop` with `data-pick`, radios in `ui-menu-pop` | The pick of one for a list too long for chips; posts without a script; `field`, `wide`, `fit`, `submitWith`, `cmd`; under its line on a phone too; an open one lifts the clipping of the boxes round it |
| `SearchField` | A search `<input>`, magnifier first, submit inside | Its label as the placeholder; `data-filter` for the frame script |
| `RecordPicker` | A `<select data-picker>`, typed to find by the frame script | `search` from 3 letters; `adds` sends `<name>New`; floats in a dialog; an option's `hue` ("Kind: name") shows initials and a kind chip |
| `Board`, `BoardCard` | `.ui-lanes` of `.ui-lane`, cards `.ui-deal` | Lanes fill the screen (`--lanes-top`; `fit`: as tall as the cards); drag or Move to; phone: chip row, one column; `closed` takes no drops; `/ui/lift.js` lifts the card, tints lanes, opens a slot, flies a miss back |
| `SecretInput` | A text `<input>`, typing hidden (`ui-secret`), `autocomplete="off"` | Not a password box |
| `FormField`, `AddField`, `FormErrors`, `FieldGrid` | `<label>`, control, hint, error; an alert summary; a grid | `aria-describedby`, `aria-invalid`; summary links fields; `Textarea` `maxLength` gets a counter; short fields share rows; `AddField` is a "+ Note" chip that opens its box; class `ui-amount`: the one number, big |
| `InfoTip`, `FormField` `info` | A round button (`ui-info`) and a popover note (`ui-info-tip`) | "About {label}"; tap or `interestfor` hover |
| `Dialog`, `DialogButton`, `DialogClose`, `ConfirmDialog`, `DialogSection` | `<dialog closedby="any">` with `command` attributes | One plain card in the middle of the screen at every size (30 rem, 36 with `FieldGrid`, `wide` 46) that grows from its button; `about` shows the face or logo it is about, a lone `icon` is not drawn; only the body scrolls. Never nested. Confirm (`about`, `until` a day) focuses Cancel, may demand a typed word; `filled`: one for many rows, each opener's `data-fill-row` fills it. With `form`: a discard question after an edit; Ctrl/Cmd+Enter submits |
| `CodeChip` | `<button class="kit-code" data-code data-ctx>` | An error code that opens the one error popup; `Notice` takes `code` |
| `Popover` | The popover API | Dismissed by a tap outside; centred without the script |
| `PeekPanel` | The panel a record opens in, on top of its list | Arrows, Open, Close; mark and name; `wide` 440 px |
| `Tabs`, `Pagination` | `<nav>` of links | Tabs in a grey track (`ui-tabs`), the marked one raised, never bold, with `icon` and `count`; arrow keys; `rel="prev"`/`"next"`, ends disabled |
| `Table` | `<table>` from 640 px, cards under it | A card: one title, three data points, one status; numbers right in tabular figures; the empty state one line (`ui-table-empty`); with `select`, a 44 px tick per row for a `BulkBar`; with `opens`, the whole row or card opens its title link and ends in a chevron |
| `BulkBar` | A `<form>` to the screens' `/do/bulk` | Counts the ticks and waits for one; a destructive action asks and is red; posts without the script |
| `Badge`, `StatusPill` | `<span>` | Four health states, always a dot and a word |
| `Checklist` | `<ul>` | Each check an icon, its state in words, what was found, and what to do |
| `Skeleton`, `EmptyState` | `<div aria-hidden>`; `<section>` | No shimmer under reduced motion; one icon, two lines, one action; no border inside a box |

**Page blocks.** `Panel`, `Section` (heading mark and `count`; with `icon`, a coloured edge and tile), `Notice` (a quiet callout:
`.ui-note`), `Halted` (a stopped part), `LookSwitch`, `PlayLine` (a drawing on a stage), `Toasts`, `Stats` (by `Figures`), `ActionRow`, `ProblemNotice`,
`Loaded`, `Done` and `when`: an API answer is shown with `Loaded`, a problem
`ProblemNotice`, an outcome `Done`.

**Chips and toasts.** A chip is `.ui-chip` (`CHIP_BASE`, current `CHIP_CURRENT` = `ui-chip-on`): a
bordered rounded square, 8 px corners, 13 px words, 32/36 px, tinted when current or ticked. Every
outcome is a toast in `Toasts`, bottom right on a computer, the foot of a phone (a refusal at the
top), scripts' own by `oltremSay` (say.js): a mark or the row's face, one Undo, a ring for the time left; ok and info leave after six seconds unless
hovered or focused; a refusal or `keep` stays. `ProblemNotice` marks `data-refused`, by which the
script refills the refused form.

**The toolbar.** `ChipRow` is `ui-filters`, `CommandRow` and `ActionRow` `ui-cmds`. The page is a
wrapping row: the head and commands share the first line, search and filters side by side under
it, so content starts in the top fifth.

**Classes the screens wear.** `main.ui-page` carries its group's `data-hue` (a soft wash, picked
chips, table heads, hovers). Search: `ui-gs` (`/ui/find.css`). Home: `ui-hw`
(its sheets `/ui/home-*.css`). Lists:
`ui-rlist` > `ui-rrow` (`-name`, `-perms`, `-held`, `-go`), `ui-mlist` > `ui-mrow` (`-name`,
`-text`, `-needs`, `-box`, `ui-mrow-warn`), `ui-spec` (`-group`, `-head`, `-row`,
`-needs`), `ui-presets`, `ui-role-top`, `ui-role-note`, `ui-role-tools`. Cards: `ui-tgrid` (16.5
rem columns), `ui-tcard` (`-title`, `-go`, `-sub`, `-foot`, `-link`) with its tile, `ui-tag`,
`ui-scard` (`-head`), `ui-parts` (a chip row there is one segmented control),
`ui-footbar` (a save bar at the foot). A form of four parts or more is `FormParts`, `FormPart` and
`PartsBar`: closed rows that say what they hold, one open at a time, one Save (`/ui/longform.js`). Also, `ui-steps`. Connecting a service:
`SetUpSteps`, `SetUpSignIn`, `SetUpWhy` and `SetUpPress` (`set-up.tsx`), in Add a service's panel.
Logos: `ui-logo` (40 px, white in light, clear in dark; `inkOf(colour)` for a mark too dark there)
and `ui-brand` (the Apps tile, the mark in `--ui-on-brand` on `--brand`). A sidebar group's
heading folds it (`data-fold`, `data-folded`).

`AiMark({ mark, size, label })`: one of 41 AI marks as inline svg, from the map `pnpm ui:build` generates.
