---

title: "Design System — 'Midnight Slate'"
status: active
audience: [ai, technical]
last_verified: 2026-12-04
verified_against: [code]
owner: harshil
related_code: [src/styles/, src/components/ui/, src/components/navigation/Sidebar/]
tags: [css, tokens, theming, accessibility, motion]
---

# Design System — "Midnight Slate"

> **TL;DR (non-technical):** The visual design system ("Midnight Slate") — the colors, surfaces, spacing, and component patterns that keep the admin UI consistent.

> **How to read this doc.** The token values in §2 are the shipped values in
> `src/styles/themes/*.css`. Sections describing patterns the code never adopted
> are marked ***target, not implemented*** — §2.9, §6.1, §6.2, §6.3, §6.4, §7.4,
> §8.1, §8.2 and §9. A target is a thing to build, **not** a description of what
> is on screen; do not cite one as current behaviour. Baseline v4.6 (2026-05-25:
> theme default changed to hardcoded dark, OS detection removed); re-verified
> 2026-09-14 and 2026-09-20.

---

## 1. Design Philosophy

**"Every pixel earns its place."**

The cf-admin design system delivers a professional command center aesthetic rivaling Linear, Raycast, and Vercel. Four guiding principles:

1. **Linear-Minimal DNA** — Ultra-clean surfaces, generous whitespace, single accent family. The UI disappears; the content speaks.
2. **Rich Color Harmony** — Depth through controlled surface elevation and OKLCH perceptual uniformity — not flat monochrome.
3. **Alive But Truthful** — Every animation communicates real system state. Health pulses reflect actual uptime. Counters animate to real values. No decorative noise.
4. **Edge-Native Performance** — All design decisions respect the Cloudflare Workers CPU budget and $0 infrastructure constraint.

### Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Aesthetic Direction** | Linear/Raycast minimal | Professional, content-first |
| **Primary Accent** | Blue-500 (`#3b82f6`) | Linear's actual accent. Works on both themes. |
| **Theme Strategy** | Dark (default) + Light toggle | Cookie-persisted, SSR-compatible, dark hardcoded default (no OS detection) |
| **CSS Architecture** | Two paradigms: Tailwind utilities + Component CSS with tokens | Kill inline styles, kill raw hex values |
| **Animation** | Purposeful only — every animation shows real data | No decorative-only effects |

### What Was Eliminated

Verified 2026-09-20 — each of the first five has **0 occurrences** in `src/`:

- `#00e5ff` neon cyan interactive accent → replaced by Blue-500
- `rgba(99,102,241,...)` indigo interactive accents
- `rgba(139,92,246,...)` violet interactive accents
- `zoom: 1.1` on DashboardController
- `data-theme="slate"` attribute → replaced by `data-theme="dark"`

The two below were **not** eliminated and are tracked debt, not achieved states:

- Inline `style={{}}` objects and raw hex in components — held by `.ratchet.json`
  `A6` / `A7` (the counts may fall, never rise). Measured 2026-11-03: **626
  `style={` lines across 76 `.tsx` files** (A6), and 251 raw six-digit-hex lines in
  45 files under `src/components/`. Many are static, not computed (e.g. the
  sidebar's `280px`/`72px` width and `CommandPalette.tsx`'s inline `animation:`).
  `coding-standards.md` §1/§3 uses the same ratchet framing.
- `window.location.reload()` — **5 call sites remain** (counted 2026-11-03): three
  components (`InquiriesDashboard.tsx`, `UserSettingsPanel.tsx`, `ui/RequestAccess.tsx`),
  `ui/ErrorBoundary.tsx`, and the page one API route returns
  (`src/pages/api/storage/request/[token]/index.ts`). What
  went away is the *automatic* CMS/dashboard refresh reload; explicit
  user-triggered reloads are still the pattern.

---

## 2. Design Tokens

**File:** `src/styles/themes/dark.css` and `src/styles/themes/light.css`

### 2.1 Accent System — Blue-500 Family

```css
/* Dark Theme */
--theme-accent:        oklch(0.637 0.191 264.1);   /* #3b82f6 — Primary interactive */
--theme-accent-hover:  oklch(0.707 0.165 264.1);   /* #60a5fa — Hover state */
--theme-accent-muted:  oklch(0.637 0.191 264.1 / 0.15);
--theme-accent-glow:   oklch(0.637 0.191 264.1 / 0.40);
--theme-accent-subtle: oklch(0.637 0.191 264.1 / 0.08);

/* Light Theme — darker shade for contrast on white */
--theme-accent:        oklch(0.546 0.245 264.1);   /* #2563eb */
--theme-accent-hover:  oklch(0.488 0.243 264.1);   /* #1d4ed8 */
```

### 2.2 Surface Elevation (5 Layers)

```
L0 → L1 → L2 → L3 → L4
bg     surface  raised  overlay  elevated
(page) (sidebar)(cards) (modals) (tooltips)
```

```css
/* Dark (src/styles/themes/dark.css, 2026-09-14) */
--theme-bg:               #080e1a;
--theme-surface:          #0f172a;
--theme-surface-raised:   #1e293b;
--theme-surface-overlay:  #2d3a4f;
--theme-surface-elevated: #3c4b63;

/* Light */
--theme-bg:               #F8FAFC;
--theme-surface:          #FFFFFF;
--theme-surface-raised:   #F1F5F9;
--theme-surface-overlay:  #E2E8F0;
--theme-surface-elevated: #CBD5E1;
```

### 2.3 Text Hierarchy

```css
/* Dark (dark.css, 2026-09-14 — the ratios below were computed for the old
   #121214 / zinc palette and have NOT been re-measured for the slate palette;
   see ACCESSIBILITY.md §4) */
--theme-text-primary:   #ffffff;
--theme-text-secondary: #cbd5e1;    /* slate-300 */
--theme-text-tertiary:  #94a3b8;    /* slate-400 */
--theme-text-muted:     #64748b;    /* slate-500 */
```

> **Rule:** `--text-muted` for large text (≥14px bold or ≥18px) only — never for essential information.

### 2.4 Border System

```css
/* Dark (dark.css, 2026-09-14) */
--theme-border-subtle:  rgba(148, 163, 184, 0.05);
--theme-border-default: rgba(148, 163, 184, 0.10);
--theme-border-strong:  rgba(148, 163, 184, 0.20);
--theme-border-accent:  rgba(59, 130, 246, 0.45);
```

### 2.5 Glassmorphism Tokens

```css
/* Dark (dark.css, 2026-09-14) */
--theme-glass:         rgba(8, 14, 26, 0.70);
--theme-glass-strong:  rgba(15, 23, 42, 0.88);
--theme-glass-border:  rgba(148, 163, 184, 0.08);
--theme-glass-hover:   rgba(30, 41, 59, 0.80);
--theme-glass-inner:   inset 0 1px 0 0 rgba(255, 255, 255, 0.05);
```

### 2.6 Section Colors (Navigation Identity Only)

Section colors identify sidebar sections — NOT used for interactive elements (buttons, links, focus rings always use `--theme-accent`).

**Seven** tokens exist, and the two themes do not agree on all of them:

| Token | Dark | Light | Intended for |
|---|---|---|---|
| `--theme-violet` | `#b794f4` | `#0d9488` (**a teal**) | Admin, Users, Roles |
| `--theme-cyan` | `#22d3ee` | `#0ea5e9` | Dashboard, Analytics |
| `--theme-amber` | `#f6ad55` | `#d97706` | Reports, Billing |
| `--theme-emerald` | `#4ade80` | `#10b981` | CMS, Content |
| `--theme-blue` | `#60a5fa` | `#3b82f6` | AI Server, Chatbot |
| `--theme-rose` | `#fb7185` | `#e11d48` | Logs, Audit |
| `--theme-red` | `#f87171` | `#ef4444` | Danger, destructive |

⚠️ **Violet has a token but no `data-section` wiring** (re-verified 2026-09-20).
The 2026-09-14 pass fixed the token itself in both theme files — it had been
mis-typed as a second `--theme-emerald`, so `--theme-violet` (consumed by
`src/lib/bookings/constants.ts`) resolved to nothing — but the *same* mis-typing
in the section plumbing was never repaired:

- `src/styles/global.css` declares the `--color-section-emerald-*` group
  **twice** where the violet group belongs, so `--color-section-violet-*` does
  not exist.
- `src/styles/sections.css` has **two identical `[data-section="emerald"]`
  blocks** and no `[data-section="violet"]`; its own header comment reads
  `data-section="emerald|cyan|amber|emerald|blue|rose|red"` — emerald twice,
  violet absent.
- Nothing in `src/` sets `data-section="violet"`. Live usage: blue ×6, cyan ×4,
  emerald ×2, red ×2, rose ×2, amber ×1.

Also note the light theme: `--theme-violet` is `#0d9488`, so a "violet" section
would render **teal** on light. Fix the CSS before relying on either.

Applied via the `data-section` attribute; children consume `var(--section-color)` etc.

### 2.7 Semantic Status Colors

```css
/* Dark */
--theme-success: #4ade80;
--theme-warning: #f6ad55;
--theme-danger:  #f87171;
--theme-info:    #60a5fa;
```

### 2.8 RBAC Role Badge Colors

```css
/* global.css, 2026-09-14 — only these four exist; there is no --color-role-owner.
   Runtime role badges use the .role-badge--{vendor_support|owner|admin|manager|staff|viewer|suspended}
   classes in global.css instead. */
--color-role-dev:        var(--theme-red);       /* Red */
--color-role-superadmin: var(--theme-amber);     /* Amber */
--color-role-admin:      var(--theme-emerald);   /* Emerald (not violet) */
--color-role-staff:      var(--theme-blue);      /* Blue */
```

### 2.9 Typography

```css
--font-family-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
--font-family-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Consolas, monospace;
```

**Type scale (target — no such tokens or classes exist in the code as of 2026-09-14; sizes are applied per component with Tailwind utilities):** `display` (32px/800) → `headline` (24px/700) → `title` (18px/650) → `subtitle` (15px/600) → `body` (14px/400) → `body-sm` (13px/400) → `caption` (12px/500) → `micro` (11px/600) → `mono-data` (14px/500, JetBrains)

### 2.10 Component Badge Color Tokens

**File:** `src/styles/themes/dark.css`

A full set of semantic badge color tokens for status badges across the admin UI. Each color family has three variants: text color, background fill, and border color.

```css
/* Emerald — active, yes, success states */
--color-badge-emerald:        #34d399;
--color-badge-emerald-bg:     rgba(16, 185, 129, 0.15);
--color-badge-emerald-border: rgba(16, 185, 129, 0.3);

/* Amber — escalated, no, warning states */
--color-badge-amber:          #fbbf24;
--color-badge-amber-bg:       rgba(251, 191, 36, 0.15);
--color-badge-amber-border:   rgba(251, 191, 36, 0.3);

/* Blue — info, relocation service */
--color-badge-blue:           #60a5fa;
--color-badge-blue-bg:        rgba(59, 130, 246, 0.15);
--color-badge-blue-border:    rgba(59, 130, 246, 0.3);

/* Slate — neutral, unknown states */
--color-badge-slate:          #94a3b8;
--color-badge-slate-bg:       rgba(100, 116, 139, 0.15);
--color-badge-slate-border:   rgba(100, 116, 139, 0.3);

/* Red — danger, error, cancelled */
--color-badge-red:            #f87171;
--color-badge-red-bg:         rgba(248, 113, 113, 0.15);
--color-badge-red-border:     rgba(248, 113, 113, 0.3);

/* Purple values, but the token is named "teal" in dark.css (2026-09-14) */
--color-badge-teal:           #c084fc;
--color-badge-teal-bg:        rgba(192, 132, 252, 0.15);
--color-badge-teal-border:    rgba(192, 132, 252, 0.3);
```

**Usage:** The `.chatbot-badge-*` selectors that read these variables were deleted with the old Chatbot stylesheets on 2026-11-04 (the Chatbot pages use the kit's `ck-badge`); check for other readers before changing a value.

**Rule:** When adding a new badge color, add the three-variant token group here first, then reference `var(--color-badge-*)` in component CSS. Never write raw hex values for badge colors.

---

### 2.11 Spacing, Radius, Shadow, Motion

```css
/* 4px grid spacing: plain custom properties in a :root block, not @theme keys (see the warning below) */
--spacing-xs: 4px;  --spacing-sm: 8px;  --spacing-md: 16px;
--spacing-lg: 24px; --spacing-xl: 32px; --spacing-2xl: 48px; --spacing-3xl: 64px;

/* Border radius */
--radius-sm: 6px;   --radius-md: 10px;  --radius-lg: 14px;
--radius-xl: 20px;  --radius-2xl: 24px; --radius-full: 9999px;

/* Motion (global.css) — declared, but see the warning below */
--duration-[120ms]: 120ms;  --duration-[200ms]: 200ms;  --duration-[350ms]: 350ms;
--ease-spring:   cubic-bezier(0.34, 1.56, 0.64, 1);
```

🚨 **The spacing steps are plain custom properties, not Tailwind theme keys.** They sit in a
`:root` block in `src/styles/global.css`, outside `@theme`, on purpose. In Tailwind v4 a theme
key named `--spacing-<name>` also feeds `max-w-<name>`, `min-w-<name>`, `w-<name>` and
`h-<name>`, and it wins over the container scale. While they were declared in `@theme`,
`max-w-3xl` meant 64px (not 48rem) and `max-w-md` meant 16px, in 21 places: search boxes and
empty-state text a few pixels wide, and the API Access settings form squeezed into a column of
words (found 2026-09-30, from a screenshot of the live page). Use the steps as
`var(--spacing-md)` in CSS; for Tailwind spacing use the numeric scale (`p-4`, `gap-6`).
`test/theme-tokens.test.ts` fails if a `--spacing-<name>` key returns to `@theme`.

🚨 **The three `--duration-*` entries are unusable via `var()`.** `[` and `]` are
not valid CSS identifier characters, so `var(--duration-[200ms])` never resolves
and the declaration containing it is dropped — you get no transition at all.
Zero files in `src/` use that form. The real mechanism everywhere is the
**Tailwind utility** of the same name, e.g. `@apply transition-colors
duration-[200ms]`. The one `var(--duration-…)` call site in the repo
(`src/components/ui/AccessDeniedView.astro`) names `--duration-normal`, which was
never defined, and works only via its literal `200ms` fallback. Renaming the
three to `--duration-fast/normal/slow` is an open code change.
`coding-standards.md` §7 is the normative statement of this rule and agrees.

---

## 3. CSS Architecture

**Rule: Two paradigms only.**

| Paradigm | Use For |
|----------|---------|
| **Tailwind utilities** | Layout, spacing, sizing, flexbox, grid, responsive |
| **CSS Custom Properties + Component CSS** | Colors, animations, pseudo-elements, glassmorphism |

**Banned for new code:** Inline `style={{}}` in JSX (except dynamic computed values from ResizeObserver), raw hex/rgba in component code, `onMouseOver` style manipulation (use CSS `:hover`).

*Existing violations are held, not eliminated: `.ratchet.json` `A6` (inline-style
lines) and `A7` (raw-hex lines) may fall but never rise. See §1 for the measured
counts — this is a burn-down, not a clean tree.*

### File Structure

```
src/styles/
├── global.css              ← @import orchestrator + @theme bridge + base resets
├── themes/
│   ├── dark.css            ← :root dark tokens (includes --color-badge-* variables)
│   └── light.css           ← :root[data-theme="light"] tokens
├── sections.css            ← data-section attribute color resolution
├── utilities.css           ← Custom utility classes (.sr-only, etc.)
├── bookings.css            ← Bookings dashboard styles
├── components/             ← Component-scoped CSS (2026-09-14 listing)
│   ├── seo-patterns.css  (blog-studio.css, its three unused button styles, was removed 2026-11-08)
│   ├── console.css      ← the console kit, `.ck-*` (§9.9, 2026-10-10)
│   └── shell.css        ← the frame, `.sh-*` on the `--nav-*` colours: sidebar, top bar, phone menu, page search, toasts (§5, 2026-10-27)
│                          (the old `chatbot/` folder of nine stylesheets was deleted 2026-11-04: the Chatbot pages are on the kit)
└── pages/                  ← Page-level overrides
    ├── chatbot-insights.css  ← the WhatsApp bot's Overview and seven tabs on the PostHog page's scene (`ph-scene[data-part='chatbot']`): a teal accent per theme, then `bt-` pieces: status strip, likely-range bars, flag cards, allowance meter, server parts, chat thread (2026-11-05)
    ├── chatbot.css  ← the Chatbot section's frame (`ch-`: hues `chat` and `whatsapp`, the page bar, figures, segmented sub-pages; 2026-11-05) and its `cb-` pieces on the kit: the daily token chart, the conversation thread, prompt previews, the form grid, the save bar (2026-11-04)
    ├── audit.css, cron.css  (diagnostics.css was removed 2026-10-17 with Diagnostics)
    ├── github.css, settings.css  ← the GitHub and Settings pages' own rules on the console kit (2026-10-10)
    ├── health.css  ← System health's own look on the kit's frame: hue `pulse`, monitor band, pulse line, triage board (2026-10-17)
    ├── page-registry.css  ← Page Registry's own rules on the console kit: page rows, role matrix, person choices (2026-10-14)
    ├── privacy-dashboard.css  (session-registry.css was removed 2026-10-10 with the old Sessions screens)
    └── sessions.css  ← the Sessions page's `ss-` pieces on the kit: its bar and figures row, record rows, filter rows, setting blocks with a jump row, the save bar (2026-10-24)
```

*(Listing re-checked 2026-09-20 — 23 files; `pages/cron.css` landed with the
cron control plane on 2026-09-16. Run `find src/styles -type f` rather than
trusting this tree if the two disagree.)*

Component and page CSS are **NOT** imported in `global.css` (exceptions: `access-editor.css` and `skeleton.css`). Each component/page imports its own CSS — Astro handles per-route code splitting automatically. *(A "67–86% per-page payload reduction" has been claimed for this since the split; no measurement of it exists in the repo, so treat the direction as right and the number as unverified.)*

**Note on widget shared utilities:** The canonical shared widget file is `src/components/dashboard/widgets/WidgetShared.tsx`. The former `WidgetSharedV2.tsx` was merged into it and deleted (Phase 3B). All imports must reference `WidgetShared`, never `WidgetSharedV2`.

**CSS layer precedence:** `@layer base` → `@layer components` → `@layer utilities` (Tailwind utilities win).

---

## 4. Theme System

### 4.1 Detection Cascade

```
1. Cookie cf_admin_theme → "dark" | "light"     (user's explicit toggle choice)
2. Default: "dark"                                   (hardcoded — OS preference NOT respected)
```

### 4.2 Zero-FOWT SSR Integration

`data-theme` lives on `<html>` (the `:root`). A blocking `<script is:inline src="/scripts/theme-init.js">` in `<head>` (an external 511-byte file, not inline script text — it carries the CSP nonce) reads the cookie and, if no cookie exists, defaults to dark. It does not check `prefers-color-scheme`; the one place that still does is the `system` option in `UserSettingsPanel.tsx`, which clears the cookie and reads `matchMedia` once (and `admin_user_settings.theme` defaults to `'system'`). The attribute is set synchronously before paint.

```css
/* dark.css */
:root, :root[data-theme="dark"] { /* dark tokens */ }

/* light.css */
:root[data-theme="light"] { /* light tokens override :root defaults */ }
```

### 4.3 ThemeToggle Component

Lives in its own file `src/components/navigation/ThemeToggle.tsx` (the top bar's button, from 640px wide), and the account menu at the foot of the sidebar has the same switch (`SidebarProfile.tsx`). Both call `switchTheme` in `src/lib/theme-client.ts` (since 2026-10-27): it updates `document.documentElement.dataset.theme` immediately, sets the `cf_admin_theme` cookie (1 year, SameSite=Strict), POSTs the choice to `/api/settings/user` so it persists in D1, and dispatches `CustomEvent('theme-change')` for components that re-render on theme. Each switch watches `data-theme` (`onThemeShown`), so its icon follows a change made by the other or by Settings. The OS preference `matchMedia` listener was removed — the component no longer reacts to system-level theme changes.

**The phone browser's bar** (2026-10-27) takes the top bar's colour, `--nav-bar` (the theme's `--theme-bg`): `AdminLayout.astro` writes `<meta name="theme-color">` from the cookie (`THEME_COLOR` in `theme-client.ts`), and `theme-init.js` keeps it in step with every later change of `data-theme`, with the same two values (`test/shell-look.test.ts`). Until then the bar stayed white over the dark portal.

### 4.4 Colour themes (palettes)

Since 2026-11-08 ([spec](../specs/2026-11-08-colour-themes.md)) a second attribute rides beside
`data-theme`: `data-palette` on `<html>` names the colour theme. Slate is the default and has no
attribute: its tokens are the hand-made ones in `dark.css` and `light.css`. Every other theme is
nine seed colours per mode (`src/lib/themes/catalog.ts`), and `deriveTokens`
(`src/lib/themes/derive.ts`) works out every `--theme-*` and `--nav-*` token from them.
`AdminLayout.astro` writes that theme's CSS for both modes into `<style id="cf-look">` from the
`cf_admin_look` cookie, as `:root[data-palette="x"][data-theme="dark|light"]` rules, which outrank
the stylesheets, and `data-bar-light`/`data-bar-dark` give `theme-init.js` the browser bar's
colour. `showLook` in `theme-client.ts` swaps them in place when someone picks a theme on Settings.

What this means for a component:

- **Paint with tokens only.** A colour from a token follows every theme. An old Tailwind colour
  class (`text-slate-400`, `bg-blue-500`) follows it through `src/styles/themes/bridge.css`, which
  points Tailwind's colour variables at the tokens under a colour theme or the light mode; a hex
  value in a stylesheet does not (the backlog is in MAINTENANCE (private)).
- **Words on a filled accent or danger button** use `--theme-on-accent` and `--theme-on-danger`,
  black or white by contrast, never a fixed `#fff`. The second chart colour is `--theme-accent-2`.
- **The sidebar's group colours** (`--nav-hue-*`, the section hues) stay Slate's in every theme so
  a group is found by its colour; only the colour-blind safe theme sets its own.
- **Motion:** a theme change and the light/dark switch run in `document.startViewTransition`
  when the browser has it, and at once under `prefers-reduced-motion`. A press on the light/dark
  button or a theme chip spreads the new colours out from the press as a growing circle
  (`switchTheme(next, tapPoint(e))`); any other change cross-fades.
- **The account menu** at the foot of the sidebar holds the built-in themes too: a sideways row
  of dots (`.sh-theme`, shell.css), each the theme's background and accent in the mode on screen,
  the one shown ringed; a tap puts the theme on and keeps it (`pickPalette`), spreading out from
  the dot. Your own colours and shared themes stay on Settings.
- **Page motion** (`src/styles/components/motion.css`): on every page the content area rises in
  from a light blur on the first load and after each page change, and on the console-kit pages the
  header and sections arrive one after another (60 ms apart, up to four steps). Only without
  `prefers-reduced-motion`, and never on the Sentry console, Analytics or PostHog, whose own
  motion rules decide when a part arrives
  ([loading screens](../specs/2026-11-03-loading-screens.md)).
- **Contrast:** every built-in theme passes WCAG 2.1 AA in both modes (`src/lib/themes/contrast.ts`,
  `test/theme-engine.test.ts`); a new built-in theme is one entry in `PALETTES` and must pass too.

---

## 5. Page Layouts

**Philosophy:** Each page gets the density its content demands.

### Shell Structure (`AdminLayout.astro`)

```
Wide (1024px and up), since 2026-10-27        Phone and narrow screens
┌────────┬───────────────────────────────┐   ┌────────────────────────┐
│ ◉ Name │ TopBar: crumbs · 🔍 ⟳ ☾       │   │ ☰ Page name     🔍  ⟳ │ TopBar
├────────┼───────────────────────────────┤   ├────────────────────────┤
│ Search │ <main id="main-content">      │   │ <main id=             │
│ pages  │   <slot />                    │   │   "main-content">     │
│ ▍page  │                               │   │   <slot />            │
│        │                               │   │                       │
│ you ▴  │                               │   └────────────────────────┘
└────────┴───────────────────────────────┘   ☰ opens the same sidebar from
 one colour, one line between the parts        the left on the shared Dialog
```

The frame's look lives in `src/styles/components/shell.css` (`sh-*` classes on one set of
`--nav-*` colours, set on `:root` for each theme); its design and contrast figures are in the
[portal frame spec](../specs/2026-10-27-portal-frame-look.md). It is edge to edge: the sidebar
runs down the screen's left edge, the top bar along the top of the page, and one `--nav-line`
divides them, with no margin, panel, rounded corner or backdrop. The sidebar's name row is as
tall as the top bar (56px), so the line under it carries straight on as the top bar's.
`--nav-bg` and `--nav-bar` are the theme's own `--theme-bg`, so the frame and the page are one
colour. There is no `--sidebar-width` token. *(Corrected 2026-09-14; redrawn 2026-10-27, first
as a glass pane beside a page panel, then the same morning edge to edge on Harshil's ask.)*

**The top bar** (`TopBar.tsx`, 56px, along the top of the page): wide, the breadcrumbs (a
`<nav aria-label="Breadcrumb">`), then a "Search pages" pill with the shortcut written as the
computer writes it (⌘K on Apple devices, Ctrl K elsewhere, `navigation/shortcut.ts`), "Reload
this page" and the theme. On a phone: the menu button, the page's own name, search and reload,
each 44px; the theme and the account are in the menu. **The account has one place**, the foot
of the sidebar and of the phone menu (`SidebarProfile.tsx`): initials, name and role; pressed,
it opens above itself with the email, the theme switch, Settings and Sign out. Until
2026-10-27 the top bar had a second account menu, with "Sign out" there and "Log out" in the
sidebar.

### Per-Page Strategies

| Page | Layout | Max Width |
|------|--------|-----------|
| Dashboard | Dense 2-column bento grid | 1400px |
| CMS/Content | Spacious editorial — 2-col (editor + sidebar) | 1200px / editor 720px |
| Table pages | Full-width with horizontal scroll on mobile | none |
| Chatbot Admin | Split panel — tabs + detail | none |
| Auth/Login | Single centered card | 400px |

### Sidebar States

| State | Width | Trigger |
|-------|-------|---------|
| Expanded (default when the cookie is absent) | 240px | Page load |
| Collapsed | 64px | The arrow button at the top left (saved to the `cf_admin_sidebar_collapsed` cookie). Only the width moves (200 ms); every icon keeps its place and the names fade, so nothing jumps. Hovering shows a name beside each icon; it does not re-open the sidebar |
| Hidden | 0 | < 1024px breakpoint; the top bar's menu button opens it from the left on the shared Dialog (`layout="side"`, as wide as its widest row between 13rem and 19rem and never more than 86% of the screen, rows 44px tall), which keeps the keyboard inside it and closes on Escape, the close button or a press beside it. A hand-made overlay until 2026-10-27 |

Since 2026-10-10 the sidebar stays on screen from page to page (EF-9 in
[EFFICIENCY-TODO](../EFFICIENCY-TODO.md)): it is not redrawn on a click, so it
keeps its scroll position and its open or closed state.

**Its look** (Harshil, 2026-10-10): 240px open, which fits the longest page name
with room for a badge (it was 280px, which left a wide empty strip on the right).
Page names are Inter at 14px, medium weight, slate-300 in the dark theme
(slate-600 in the light one) and white on hover or when current; the icons and
group titles take their section colour at the 400 tint in the dark theme
(since 2026-10-27 `--nav-hue-*` and `[data-nav-hue]` in
`src/styles/components/shell.css`; until then `SECTION_ACCENT` in `Sidebar/config.ts`). The page list scrolls with the slim
4px bar of `.sidebar-scroll` in `global.css`: never put a standard
`scrollbar-width` or `scrollbar-color` on it, because Chrome and Edge then drop
the slim bar for their own, with arrows and a grey track
(`test/sidebar-look.test.ts`). Closed, the list scrolls with no bar at all
(`.sidebar-scroll[data-closed]`): on the closed rail the bar's 4px came off each
row, so the highlight behind an icon was narrower than tall and sat left of the
icon (Harshil's report, 2026-10-10).

**Its look since 2026-10-27** (the [portal frame spec](../specs/2026-10-27-portal-frame-look.md)):
a sidebar system on the `--nav-*` colours, the way IBM Carbon's UI shell and shadcn's
`--sidebar-*` keep their own set. The sidebar (`.sh-pane`) draws its dividing line as a shadow,
so the closed rail's 64px leave a 40px row and `ROW`'s 11px padding centres the icon. The
portal's mark (a white paw on a cyan-to-blue tile, drawn inline since 2026-11-19, `--nav-mark-*`) sits beside "Madagascar" over "Admin portal". Page names are `--nav-fg-2`.
Each group of pages has a colour of the frame's set (`hue` in
`src/lib/access-center/categories.ts`, a `data-nav-hue` that picks a `--nav-hue-*` token, the
400 step in the dark theme and the 600 in the light one, 700 for amber): its icons, a dot before
its group name, and the tint and 3px left marker of its page on screen, whose words are bold.
The page search marks its options the same way; the sub-page rows (`RegistryTabs.astro`) mark
their current tab in the portal's blue (`--nav-current`). Group names are `--nav-fg-3`. A count
badge is rose, `LIVE` green. These replace the slate-300 names, the group colours as Tailwind
classes (`SECTION_ACCENT`, removed: faded to 80 %, most light ones fell under 3:1) and the
morning's ink pill. For one evening the icons were all one colour; Harshil turned that down, so
the group colours came back as tokens.

### Login Portal — "Midnight Slate" *(historical — there is no login page; Cloudflare Access hosts login and `src/pages/index.astro` is the access-denied / dev gate. The drifting orbs and the `feTurbulence` noise lived in `AdminLayout.css` until 2026-10-27, when they were removed: the frame of §5 has no backdrop)*

Single-column centered card on `#09090b` background with three ambient gradient orbs (Cyan, Slate, Deep Blue at 0.06–0.12 opacity) + SVG `feTurbulence` noise texture at `opacity-[0.015]`.

```css
/* Glassmorphic card */
background:  rgba(255,255,255,0.035);
border:      1px solid rgba(255,255,255,0.08);
backdrop-filter: blur(40px);
box-shadow:  0 0 0 1px rgba(34,211,238,0.06),
             0 20px 50px rgba(0,0,0,0.5),
             0 0 80px rgba(34,211,238,0.06);
```

---

## 6. Animation & Motion

**Rule:** Animations communicate real system state. No decorative noise (exception: ambient background orbs).

### 6.1 Motion Tokens

```css
/* Declared in global.css — but usable ONLY as Tailwind utilities, not via var().
   See the warning in §2.11: `var(--duration-[200ms])` cannot parse. */
--duration-[120ms]: 120ms;  /* hover, focus rings      → class: duration-[120ms] */
--duration-[200ms]: 200ms;  /* panel reveals, tabs     → class: duration-[200ms] */
--duration-[350ms]: 350ms;  /* page transitions        → class: duration-[350ms] */
--ease-spring:      cubic-bezier(0.34, 1.56, 0.64, 1);   /* emphasis — usable via var() */
/* Target only — never defined: --duration-fast/normal/slow, --ease-out, --ease-in */
```

### 6.2 Truthful Animations *(target, not implemented — only the health dots exist; re-verified 2026-09-20)*

- **Health dots** pulse only when healthy (green, 3s); static red = down; amber slow-pulse = degraded — *shipped*
- **Stat counters** animate from 0 → real value using a `useAnimatedCounter` hook (ease-out curve, 800ms) — *target; `useAnimatedCounter` does not exist anywhere in `src/`*
- **Quota bars** animate width to real usage percentage; color changes at warning/critical thresholds — *target*
- **Activity feed** new items slide in from top with `slideInFromTop` + spring easing — *target:* no `@keyframes slideInFromTop` is defined in `src/` and nothing uses the name (re-checked 2026-12-04: the inline `animation:` that `src/components/navigation/CommandPalette.tsx` once had is gone, so the old missing-keyframes defect no longer exists).

### 6.3 Standard Patterns *(target — `useAnimatedCounter`, `slideInFromTop`, `.bento-card:nth-child` stagger and `.skeleton` do not exist in the code as of 2026-09-14; only `fadeIn` in `utilities.css` does)*

```css
/* Fade-in for content loads */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Staggered bento card entrance */
.bento-card:nth-child(n) { animation-delay: calc(n * 60ms); }

/* Skeleton shimmer */
.skeleton {
  background: linear-gradient(90deg,
    var(--theme-surface-raised) 0%, var(--theme-surface-overlay) 50%,
    var(--theme-surface-raised) 100%);
  background-size: 200px 100%;
  animation: shimmer 1.5s var(--ease-in-out) infinite;
}
```

### 6.4 Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
/* 2026-09-14: the shipped block in utilities.css ends here — it only zeroes durations.
   The view-transition rules are target, not implemented. The orbs it once meant to hide are gone
   (2026-10-27), and so is the frame's backdrop. */
```

**Performance rules:** Animate only `transform`/`opacity` — never layout properties. Nothing over 500ms. Never animate what sits under frosted glass: every pane above it re-blurs on every frame (why the drifting orbs and the full-screen `mix-blend-mode` noise layer were removed on 2026-10-27, `test/shell-look.test.ts`).

### 6.5 Loading placeholders *(shipped 2026-11-03)*

The dashboard pages that read their figures after they open (Overview, Analytics, PostHog,
Sentry, Content) follow one pattern ([loading screens](../specs/2026-11-03-loading-screens.md)):
the header and options are drawn by the server; the placeholder has the page's shape (the strip
of figures, then the panels at their widths); it waits a quarter of a second before it shows
(`.sk-wait`), so an answer from a kept copy never flashes it; its bars (`.sk-bar`) take their
colour from the text around them; and a new answer changes the page in place. Both classes are
in `src/styles/components/skeleton.css`, imported by `global.css`. The console kit's
`.ck-skeleton` is the older shimmer, still used inside dialogs and lists.

---

## 7. Accessibility (WCAG 2.2 AA)

### 7.1 Contrast Ratios (Dark Theme) — *measured against the retired #121214 / zinc palette; not re-measured for the current slate tokens (ACCESSIBILITY.md §4)*

| Token Pair | Contrast | Level |
|------------|----------|-------|
| `--text-primary` (#fff) on `--surface` | 17.1:1 | AAA |
| `--text-secondary` (#a1a1aa) on `--surface` | 7.2:1 | AAA |
| `--text-tertiary` (#8a8a93) on `--surface` | 5.3:1 | AA |
| `--accent` (#3b82f6) on `--surface` | 4.8:1 | AA |
| `--success` (#4ade80) on `--surface` | 8.5:1 | AAA |
| `--danger` (#f87171) on `--surface` | 5.6:1 | AA |

### 7.2 Landmark Structure *(2026-09-14: `<div role="banner">` wraps the TopBar, not `<header class="topbar">`; the toast region has `aria-live="polite"` but no `role="status"` / `aria-label`. The skip link, `<nav aria-label="Main navigation">` and `<main id="main-content">` are as described, and since 2026-10-27 the breadcrumbs are a `<nav aria-label="Breadcrumb">` list)*

```html
<a href="#main-content" class="skip-nav">Skip to main content</a>
<nav aria-label="Main navigation" class="sidebar">...</nav>
<header role="banner" class="topbar">
  <nav aria-label="Breadcrumb">...</nav>
</header>
<main id="main-content" class="admin-main-content">...</main>
<div role="status" aria-live="polite" aria-label="Notifications">...</div>
```

### 7.3 Keyboard Shortcuts *(Ctrl/Cmd+K, Escape and arrow keys in the palette verified 2026-09-14)*

| Key | Action |
|-----|--------|
| `Tab` / `Shift+Tab` | Navigate focus |
| `Ctrl+K` / `Cmd+K` | Open command palette |
| `Escape` | Close modal/dropdown/palette |
| `Arrow Up/Down` | Navigate sidebar / palette results |

**Focus trapping.** There is no `useFocusTrap` hook and none is needed for
modals: the 50 `<dialog>` elements in `src/` get the trap natively, which is why
`RULESAd.md` §7.8 makes `<dialog>` the mandatory modal pattern. The command
palette was the exception (a plain `<div aria-modal="true">` Tab walked out of)
until 2026-10-27, when it and the phone menu moved onto the shared Dialog: the
palette's field is a `combobox` over a `listbox` of pages, so a screen reader hears
the highlighted page as the arrows move.

### 7.4 Rules *(two of these are unmet targets — see the labels)*

- Every icon-only button requires `aria-label` — *enforced by `scripts/a11y_check.py` A11Y-01, which also accepts `title`; see `coding-standards.md` §6*
- Form errors announced via `role="alert"` + `aria-describedby`
- `role="progressbar"` + `aria-valuenow` on quota bars — ***target, unmet:*** `role="progressbar"` has **0 occurrences** in `src/`
- `role="tablist"` + `role="tab"` + `aria-selected` on tabs that switch a panel in place (`ActivityCenter.tsx`, `ApiAccessView.tsx`, `ui/Tabs.tsx`). A row of links to sub-pages is navigation, not tabs: since 2026-10-10 the Website Content, Chatbot and Cloud Services rows are one component, `src/components/navigation/RegistryTabs.astro`, a `<nav>` whose current link carries `aria-current="page"`, with names from the page registry
- Color must NOT be the only state indicator — add icons/text too
- Live regions: `aria-live="polite"` on toast region and loading states

Nothing enforces the two unmet rules — `scripts/a11y_check.py` covers only
button names, `img` alt, `dialog` names, link text, positive `tabindex` and
`<html lang>`. Track them in
[`../security/compliance/ACCESSIBILITY.md`](../security/compliance/ACCESSIBILITY.md),
which the script names as the honest conformance home.

---

## 8. Responsive & Mobile

**Philosophy:** Core pages fully responsive; CRUD pages functional but simplified. Admins check dashboards on phones; they don't edit CMS hero sections on phones.

### 8.1 Breakpoints (Tailwind standard)

The sidebar has exactly **one** breakpoint — `lg` (1024px). Re-verified
2026-09-20 against `src/components/navigation/Sidebar/index.tsx`: the desktop
`<aside>` is `hidden lg:flex` and the top bar's menu button is hidden from `lg` up
(`.sh-tb-menu`); re-verified 2026-10-27.

| Breakpoint | Sidebar | Grid | Tables |
|------------|---------|------|--------|
| ≥1024px (`lg`) | Always present; 240px expanded / 64px collapsed | 2-col bento | Full |
| <1024px | The phone menu: the shared Dialog from the left (`layout="side"`, as wide as its widest row, 13rem to 19rem), opened by the top bar's menu button | 1-col stack | Scroll |

- **The 240px ↔ 64px collapse is a user preference, not a width rule** — it is
  driven by the `cf_admin_sidebar_collapsed` cookie.
- There is no 1280px tier and no separate `<768px` sidebar behaviour. The
  four-tier table this replaced described neither the code nor a plan.
- The Grid and Tables columns are *targets* and are not verified per-page here.

### 8.2 Container Queries *(target — no `@container` / `container-type` in any stylesheet as of 2026-09-14)*

Used for components that adapt to their container width (bento cards) rather than viewport width:

```css
.bento-card { container-type: inline-size; container-name: bento; }

@container bento (max-width: 450px) { .bento-inner-grid { grid-template-columns: 1fr 1fr; } }
@container bento (max-width: 280px) { .bento-inner-grid { grid-template-columns: 1fr; } }
```

### 8.3 Mobile-Specific Rules

- Touch targets: 44×44px minimum (WCAG 2.5.8)
- iOS: inputs use `font-size: 16px` to prevent auto-zoom
- Safe area insets via `env(safe-area-inset-*)` (live since 2026-10-27, when the viewport
  gained `viewport-fit=cover`; before that every inset read 0): the page panel's sides, the top
  bar's top, the main content's bottom, the phone menu, the toasts and the Dialog's sheets
- Tables transform to stacked card layout at <768px using `data-label` attributes

### 8.4 Progressive Mobile Priority

| Page | Priority | Mobile Experience |
|------|----------|-------------------|
| Dashboard | ★★★ | Full responsive, bento → cards, charts → summary fallback |
| Audit Logs | ★★★ | Table → card layout |
| Auth/Login | ★★★ | Already mobile-first |
| Chatbot Admin | ★★☆ | Tab nav, detail panel → full-screen slide |
| CMS Editor | ★☆☆ | Functional but simplified |

---

## 9. Component Patterns *(target vocabulary — see §11: as of 2026-09-14 the code has no `.btn` base / `.btn--sm` / `.badge--*` / `.input--error` / `.cell-mono` / `.toast--*` / `modalEnter`; `.bento-card` lived in `DashboardStyles.astro` until that file was deleted on 2026-09-15 (`4e60c9d`) — no `.bento-card` rule exists now; `.data-table__*` used BEM `__` until the Users table it styled was replaced on 2026-10-16, and the console kit's `ck-*__*` (§9.9) uses it now)*

### 9.1 Naming Convention

| Pattern | Example | Rule |
|---------|---------|------|
| Base element | `.btn`, `.input`, `.badge` | Noun, lowercase |
| Variant | `.btn-primary`, `.btn-danger` | `base-variant` |
| Modifier | `.btn--sm`, `.btn--lg` | `base--modifier` |
| Child | `.bento-header`, `.bento-title` | `parent-child` |

No BEM `__` double underscore. Single hyphen for children, double hyphen for modifiers.

⚠️ **The "never adopted" note above applies to the *unprefixed* vocabulary
only.** The `base--modifier` half of this convention is shipped and widespread,
under per-module prefixes: `.role-badge--vendor_support|owner|admin|manager|staff|viewer|suspended`
(`global.css`, documented in §2.8), `.hero-badge--warning/--success/--amber`
(scoped in `src/pages/dashboard/content/hero.astro` until that page was removed on 2026-10-30), plus diff badges in
`pages/audit.css` and query-kind badges (`.cron-op-badge--*`) in `pages/cron.css`. And `__` does appear: the console kit's
`ck-head__title`, `ck-tile__value` and the rest (§9.9). Read §9 as: *the generic `.btn` /
`.badge` vocabulary was never adopted; the shipped convention is a per-module
prefix with `--modifier`.*

### 9.2 Bento Card *(target — the rule below has no implementation since the dashboard remodel of 2026-09-15; dashboard cards are the shared `Card` / `MetricCard` components with Tailwind utilities)*

The fundamental dashboard widget container.

```css
.bento-card {
  background: var(--theme-surface-raised);
  border: 1px solid var(--theme-border-subtle);
  border-radius: var(--radius-lg);
  padding: var(--spacing-lg);
  container-type: inline-size;
  transition: border-color var(--duration-fast) ease;
}
.bento-card:hover { border-color: var(--theme-border-default); }
```

Modifiers: `.bento-card.primary-gradient`, `.bento-card--full`, `.bento-card--compact`, `.bento-card--interactive`

### 9.3 Button Variants

*Corrected 2026-11-08:* none of the classes below exists in `src/styles/` any more; the last three
(`.btn-primary`, `.btn-secondary`, `.btn-ghost` in `blog-studio.css`) had no user and were removed.
Buttons on the console kit are `.ui-btn` (§9.9).

| Class | Style |
|-------|-------|
| `.btn-primary` | Accent-filled, white text |
| `.btn-secondary` | Surface-raised bg, border |
| `.btn-ghost` | Transparent, low emphasis |
| `.btn-danger` | Red tinted, destructive |
| `.btn-icon` | 36×36px square, icon-only |

Base `.btn` minimum height: 36px. Sizes: `.btn--sm` (28px), `.btn--lg` (44px). All have `scale(0.98)` press-down on `:active`.

### 9.4 Badge Variants

`.badge--success/warning/danger/info` for status. `.badge--role-dev/superadmin/admin/staff` for RBAC. `.badge--neutral` for generic labels. All uppercase, `--tracking-widest`, 11px/600.

### 9.5 Form Inputs

`.input` base with Blue-500 focus ring + glow (`0 0 0 3px var(--theme-accent-subtle)`). `.input--error` uses danger color. All inputs must have associated `<label>` or `aria-label`.

### 9.6 Data Table

*Target: no `.data-table` rule exists since 2026-10-16, when the Users table that used it was
rebuilt as cards on the console kit; a list of records is `ck-cards` or `ck-table-wrap` (§9.9).*
`.data-table` with sticky headers (`position: sticky; top: 0`). Row hover uses `--theme-accent-subtle`. Selected rows use `--theme-accent-muted`. Monospace cell class: `.cell-mono`. Mobile: transforms to stacked cards via media query.

### 9.7 Toast

`.toast` slides in from right with spring easing. Left-border color signals type (`toast--success/warning/error/info`). Rendered in `role="status" aria-live="polite"` container.

### 9.8 Dialog: the one pop-up *(implemented 2026-10-10)*

Every confirm, prompt, form, detail view and drawer opens through
`src/components/ui/Dialog.tsx`, styled by `src/components/ui/Dialog.css`. It opens with
`showModal()` (the browser's top layer, so no scroll container clips it), names itself
after its title (`aria-labelledby`), closes on Escape, the close button or a press on the
backdrop, and keeps all three closed while `dismissible` is false (a save in flight). Its
content renders only while open, so a form starts fresh each time. Why it is built this way:
[`RULESAd.md`](../../RULESAd.md) §7.8.

**The frame is the panel.** The `<dialog>` itself carries the background, border and
radius, never scrolls (`overflow: hidden`), and only `.ui-dialog__body` scrolls, with a slim
6 px bar. The old pop-ups slid a card inside a transparent `<dialog>` that the browser lets
scroll, so the card's animation pushed past the frame and a small scrollbar showed beside it.
The opening animation moves the whole frame. A centred pop-up, a sheet and a drawer on a phone
are as tall as their content (`height: fit-content`), up to the screen less a small margin;
only the drawer on a wide screen and `size="full"` take the whole height. A modal dialog is
pinned to both edges of the screen, so `height: auto` would stretch every pop-up to full
height with the space below its content empty (the owner's report of 2026-10-10).
`test/dialog-look.test.ts` pins all of this.

| Prop | Values |
|---|---|
| `size` | `sm` 26rem, `md` 30rem (default), `lg` 42rem, `xl` 60rem, `full` (the whole screen) |
| `layout` | `center` (default); `drawer`: from the right on a wide screen, from the bottom on a phone; `sheet`: from the bottom everywhere; `side`: from the left everywhere, the full height (the phone menu, 2026-10-27) |
| `tone` | `accent`, `danger`, `warning`, `success`, `info`: the icon chip and the top glow |
| `icon`, `title`, `description` | the head; `headerExtra` adds a row under it (tabs, a status), `header` replaces it |
| `footer` | the buttons, right-aligned along the bottom edge |
| `bodyClass` | `ui-dialog__body--flush` for an edge-to-edge preview |
| `initialFocus`, `hideClose`, `class` | focus target, an alert with its own single button, extra classes (`ck-scope`, §9.9) |

Built on it: `ConfirmDialog.tsx` (with `showConfirm`, `showAlert` and `showPrompt` in
`src/stores/dialogStore.ts`, including the typed word for a destructive step),
`SlideDrawer.tsx` and `BottomSheet.tsx` (their old props, now thin wrappers), and since
2026-11-08 `CodeDialog.tsx`, "Confirm it's you" as one centred screen (`.ui-verify*`: a glowing
badge in the dialog's tone, the title, where the code went, the boxes, a live *Send a new code*
countdown; [PERMISSIONS-SYSTEM §10.5](../architecture/PERMISSIONS-SYSTEM.md)). Any code a screen
asks for goes in `OtpInput.tsx` (`.ui-otp*`): one real field under the boxes, the next box ringed
with a caret, a shake on a wrong code, the boxes drawn into a green tick with a glow on the right
one, nothing moving under reduced motion. Buttons and
fields inside a dialog, and on the kit pages, are `.ui-btn` (`data-variant` `primary`,
`danger`, `danger-soft`, `ghost`; `data-size="sm"`; 44 px tall on a touch screen) and
`.ui-input`.

**No hand-made pop-ups.** `test/dialog-system.test.ts` fails on a native `<dialog>`, a
`showModal()` call or a full-screen `fixed inset-0` layer outside its short allow-list, each
entry with its reason (the Email API pages, being rebuilt in their own thread; layers that
are not pop-ups, such as a section menu or a drop zone). The command palette and the phone
menu left the list on 2026-10-27, when they moved onto the Dialog (`sh-palette`, `sh-drawer`
in `shell.css`).

### 9.9 Console kit *(implemented 2026-10-10)*

`src/styles/components/console.css`, the page frame Sessions, Settings, GitHub, Page
Registry, Users (since 2026-10-16), System health (since 2026-10-17) and the eight Chatbot pages (since 2026-11-04) share (and, through `ck-scope`, a person's Access page
since 2026-10-14), on the look
of the cf-backup and cf-vps consoles. A page opts in with
`<div class="ck-page" data-hue="rose|violet|blue">` and imports the file from its `.astro`
page.

Colour has three jobs: the theme's neutrals carry the screen; a state (`data-tone` `good`,
`warn`, `bad`, `info`, `muted`) always sits beside an icon or a word, never colour alone;
the page's hue marks what the page is (its title, icon and selected tab), never a state.
The hues are mid-tones that read on the light and the dark theme alike.

| Piece | Classes |
|---|---|
| Header | `ck-head`, `ck-head__icon`, `ck-head__title` (gradient), `ck-head__sub`, `ck-head__actions`, `ck-stamp`, `ck-toggle` (Live) |
| Stat tiles | `ck-tiles`, `ck-tile` (a `button` when it opens something), `ck-tile__icon`, `__label`, `__value` (`data-unknown` for "—"), `__hint` |
| Tabs | `ck-tabs`, `ck-tab`, `ck-tab__count`: one sideways-scrolling row, every option visible |
| Filters and choices | `ck-toolbar`, `ck-search`, `ck-chips` (`data-wrap` to wrap), `ck-chip` (`aria-pressed`, or `role="radio"` with `aria-checked`) |
| Records | `ck-cards`, `ck-card`, `ck-card__open`, `ck-card__actions`, `ck-avatar`, `ck-who`; `ck-table-wrap data-stack` with `data-label` on each cell becomes a stack of cards below 768 px |
| Details | `ck-facts`, `ck-mono`, `ck-copy`, `ck-code`, `ck-details`, `ck-group`, `ck-section-label` |
| Lists and settings | `ck-list`, `ck-item`, `ck-item__text`, `__meta`, `__actions`, `ck-pick`, `ck-setting`, `ck-rename`, `ck-spaced` |
| States | `ck-empty`, `ck-notice`, `ck-skeleton`, `ck-note`, `ck-error`, `ck-badge`, `ck-dot` |

A dialog opened on a page outside the kit takes its tokens with `class="ck-scope"` (a person's
Access page and its copy dialog do).

**A page with its own look.** System health (since 2026-10-17) keeps the kit's frame, buttons,
fields, notices and `Dialog`, and replaces what made every page look alike (`ck-head`, `ck-tiles`,
`ck-tabs`, the card grid) with pieces of its own in `src/styles/pages/health.css`: a page hue
`data-hue="pulse"` defined there (cyan), a monitor band with a pulse line, readouts, channel tabs,
a priority mark of one to three bars, a triage board of tickets, and tick strips. Its light theme
mixes each state colour 72% toward the text colour, as the raw ones fall under 3:1 on white. The
design is [its spec](../specs/2026-10-17-system-health-look.md);
`test/system-health-look.test.ts` pins its colour, motion and touch-size rules.

Sessions (since 2026-10-24) keeps the kit's frame and `ck-tabs`, and replaces `ck-head` and
`ck-tiles` with one bar and a sideways row of figures that are buttons (`ss-bar`, `ss-stats`).
Its lists are dense rows (`ss-row`, a tone bar inset on the left), its alert tabs are blocks
(`ss-block`) under a jump row of chips, and an unsaved policy shows a sticky save bar
(`ss-savebar`); all in `src/styles/pages/sessions.css`, on theme tokens only. The change record
is `2026-10-24-sessions-page-redesign.md` (private).

The Chatbot section (since 2026-11-04) uses the kit as it is: its layout (`src/layouts/ChatbotLayout.astro`) wraps every page in
`ck-page data-hue="chat"` (cyan, mixed 72% toward the text colour on the light theme, as System
health does) with the page registry's tab row, and its pop-ups open inside that frame, so they
take its hue without `ck-scope`. `src/styles/pages/chatbot.css` adds only what the kit has no
piece for: bar rows (`cb-bar`), a daily token chart (`cb-days`), the conversation thread
(`cb-msg`), prompt previews (`cb-pre`), a two-column form (`cb-form`) and a sticky save bar
(`cb-savebar`), on theme tokens only (`test/chatbot-look.test.ts`). The change record is
`2026-11-04-chatbot-section-look.md` (private). *Since the evening of 2026-11-05* the bot's Overview and its seven tabs are drawn instead with
the PostHog page's scene and kit (`ChatbotLayout scene`: `an-scene ph-scene` with
`data-part="chatbot"`), so they read like the PostHog page; `src/styles/pages/chatbot-insights.css`
sets a teal accent for each theme (hex only in its token blocks) and the `bt-` pieces the kit has
no part for ([analytics design](../specs/2026-11-05-chatbot-analytics.md) §5). The WhatsApp lab
keeps the console kit frame above.

Since 2026-11-05 the section's frame is its own ([design](../specs/2026-11-05-chatbot-section-frame.md)):
the layout takes `hue` (`chat`, or `whatsapp` for the WhatsApp lab, WhatsApp's green: the
emerald leaning to cyan) and `fill` (a page that is one app window grows to the screen's height);
the tab row is `RegistryTabs variant="line"`, one underlined row with a divider before the
WhatsApp lab (`groupStart`); and each page opens on `PageBar`
(`src/components/admin/chatbot/PageBar.tsx`: `ch-bar`, a row of `Figure` pills `ch-fig`, and
`SubNav` `ch-seg`, a segmented row for a page's own sub-pages). `--ck-on-hue` is the colour on a
solid hue fill. `RegistryTabs`' default stays the pill row everywhere else.

`ck-search` and `ck-rename` work in a row and in a column alike: their 16rem flex basis
applies only inside `ck-toolbar` and `ck-item`, because in a column (`ck-group`, a pop-up's
body) a basis is a height, and it made a tall empty box around the field
(`test/console-kit-look.test.ts`).

---

## 10. Cross-References

- **RBAC role hierarchy** → See [USER-MANAGEMENT.md](../features/USER-MANAGEMENT.md)
- **Chatbot admin component inventory** → See [CHATBOT.md](../features/CHATBOT.md)
- **Login forensics CSS module** → See [LOGIN-FORENSICS.md](../security/login-forensics.md) §7
- **CSP + security headers** → See [SECURITY.md](../security/SECURITY.md) §4
- **Code-side rules (motion tokens, a11y, component size)** → See [coding-standards.md](coding-standards.md) §3, §6, §7
- **Accessibility conformance position** → See [ACCESSIBILITY.md](../security/compliance/ACCESSIBILITY.md)

## 11. Verification log

| Date | Checked | Not checked |
|---|---|---|
| 2026-12-04 | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written); §6.2's `slideInFromTop` note corrected: `CommandPalette.tsx` no longer names it | Behaviour on the live site, live data and counts not tied to a path, symbol or address |
| 2026-11-08 | **Scope-limited to §9.8's sentence on `CodeDialog.tsx` and `OtpInput.tsx`, and §4.4's account menu and page motion** against the components, Dialog.css's code boxes and verify screen, `SidebarProfile.tsx`, shell.css's `.sh-theme*` and `src/styles/components/motion.css`; `test/code-dialog.test.ts`, `test/dialog-look.test.ts` and `test/theme-engine.test.ts` pass | The rest of the document; `last_verified` left as it was |
| 2026-11-08 | **Scope-limited to the new §4.4** against `src/lib/themes/`, `AdminLayout.astro`, `theme-client.ts`, `theme-init.js`, `dark.css`, `light.css` and `Dialog.css`; `test/theme-engine.test.ts` and `test/shell-look.test.ts` pass | The rest of the document; `last_verified` left as it was |
| 2026-11-05 | §3's `pages/chatbot-insights.css` line and §9.9's note on the bot's scene, against `ChatbotLayout.astro` (`scene`), `src/styles/pages/chatbot-insights.css` and `test/chatbot-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone (local screenshots at 390 px and 1,280 px were looked at) |
| 2026-11-05 | §9.9's Chatbot paragraph (the frame: `hue`, `fill`, the line tab row, `PageBar`, `Figure`, `SubNav`), against `ChatbotLayout.astro`, `RegistryTabs.astro`, `PageBar.tsx`, `src/styles/pages/chatbot.css` and `test/chatbot-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-11-04 | §3's `pages/chatbot.css` line and the removed `components/chatbot/` folder, §4's badge-token usage note, §9.9's Chatbot paragraph, against `src/layouts/ChatbotLayout.astro`, `src/styles/pages/chatbot.css`, `src/components/admin/chatbot/` and `test/chatbot-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-11-03 | §1's tracked-debt counts re-measured (626 `style={` lines in 76 files, the ratchet's A6; 251 raw-hex lines in 45 component files) and the `window.location.reload()` sites re-listed (5: `TopBar.tsx` and `ConfigEditor.tsx` no longer have one, `RequestAccess.tsx` does); §5's sidebar colour source corrected (`SECTION_ACCENT` is gone; `--nav-hue-*` and `[data-nav-hue]` in `shell.css`); every other component name the document gives exists (`ActivityCenter.tsx`, `ApiAccessView.tsx`, `SlideDrawer.tsx`, `BottomSheet.tsx`, the sessions panels), and `useFocusTrap` still does not | Every token value, size and colour against the stylesheets; the pages in a browser |
| 2026-11-03 | §6.5 (new) against `src/styles/components/skeleton.css`, `src/styles/global.css`, the placeholders in `posthog/frame.tsx`, `sentry/frame.tsx`, `Analytics.tsx` and `Overview.tsx`, and `test/loading-screens-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-11-08 | §3's tree and import note and §9.3 against `find src/styles -type f`, the `@import` lines of `src/styles/global.css` and a search for `.btn` rules in `src/styles/` (none); the `cb-` sentence against `src/styles/pages/chatbot.css` | Every other section; the look in a browser |
| 2026-10-27 (fourth) | §5 Sidebar States (Hidden) and §8.1's phone row, against the phone menu's width in `shell.css` (`.ui-dialog.sh-drawer[data-layout='side']`) and `test/sidebar-look.test.ts` | Every other section; the width on a phone, which Harshil checks |
| 2026-10-27 (third) | §5 "Its look since 2026-10-27", against the group colours as built: `shell.css` (`--nav-hue-*`, `--nav-tint`, `[data-nav-hue]`), `categories.ts` (`hue`), `SidebarMenu.tsx`, `CommandPalette.tsx`; contrast from the tokens by `test/shell-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-27 (second) | §3 tree, §4.3 (the browser bar), §5 (shell diagram and text, Sidebar States, its look, the breakpoint table), §6.4's comment and the Login Portal note, against the edge-to-edge frame: `shell.css` (`--nav-*`), `AdminLayout.astro`/`.css`, `Sidebar/index.tsx` (64px), `SidebarHeader.tsx`, `SidebarMenu.tsx`, `config.ts`, `CommandPalette.tsx`, `RegistryTabs.astro`, `categories.ts`, `theme-client.ts`; contrast from the tokens by `test/shell-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-27 | §4.3, §5 (shell, top bar, Sidebar States, its look), §6.4, §7.2, §7.3, §8.1, §8.3 and §9.8, against the frame as rebuilt: `AdminLayout.astro`, `AdminLayout.css`, `src/styles/components/shell.css`, `Sidebar/index.tsx`, `SidebarHeader.tsx`, `SidebarMenu.tsx`, `SidebarProfile.tsx`, `utils.ts`, `config.ts`, `TopBar.tsx`, `ThemeToggle.tsx`, `CommandPalette.tsx`, `RegistryTabs.astro`, `ToastProvider.tsx`, `Dialog.tsx`/`Dialog.css` (`side`), `src/lib/theme-client.ts` and `public/scripts/theme-init.js`; the frame's contrast computed from its tokens by `test/shell-look.test.ts` | Every other section, including §7.1's table (the page tokens were not re-measured); the look in a browser, which Harshil checks on his phone |
| 2026-10-24 | §3's `sessions.css` line and §9.9's note on Sessions, against `src/styles/pages/sessions.css` (theme tokens only), `src/components/admin/users/sessions/SessionsBar.tsx`, `SettingBlocks.tsx` and `src/pages/dashboard/sessions/[...section].astro` | Every other section; the look in a browser, which the owner checks on a phone |
| 2026-10-17 | §9.1's list of shipped `--modifier` classes, by grepping `src/` (no `sr-btn` anywhere; `.hero-badge--*` scoped in `content/hero.astro`; `.cron-op-badge--*` in `pages/cron.css`) | Everything else |
| 2026-10-17 | §3's `health.css` line and §9.9's note on a page with its own look, against `src/styles/pages/health.css` (theme tokens only, `data-hue='pulse'` defined there), `src/pages/dashboard/health.astro` (`ck-page`, `data-hue="pulse"`) and `test/system-health-look.test.ts` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-17 | §3's `pages/` lines and §9.9's list of pages on the kit, against `src/styles/pages/health.css` (theme tokens only), `src/pages/dashboard/health.astro` (`ck-page`, `data-hue="violet"`) and the removal of `diagnostics.css` | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-16 | §9's `.data-table` notes and §9.9's list of pages on the kit, against `global.css` (the `.data-table`, `.toolbar-search`, `.toolbar-tab` and `.btn-cta` rules removed with the old Users table, none used elsewhere) and `src/pages/dashboard/users/index.astro` (`ck-page`) | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-14 | §3's `pages/page-registry.css` line and §9.9's list of pages on the kit, against `src/pages/dashboard/debug/pages.astro`, `src/styles/pages/page-registry.css` (theme tokens only) and `UserAccessEditor.tsx` (`ck-scope`) | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-10 | §5 Sidebar States (the closed rail's scrollbar) against `SidebarMenu.tsx`, `Sidebar/utils.ts` `ROW`, `Sidebar/index.tsx` (66px, 1px border) and `global.css` `.sidebar-scroll` | Every other section; the look in a browser, which Harshil checks |
| 2026-10-10 | §9.8's sizing against `Dialog.css` (every `height` rule) after pop-ups opened full height; §9.9's `ck-search` and `ck-rename` against `console.css` and every place they are used (`LockOutDialog.tsx`, `AlertPolicyPanel.tsx`, `SignInAlertsCard.tsx`, `SignedInPanel.tsx`, `HistoryPanel.tsx`) | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-10 | §9.8 against `src/components/ui/Dialog.tsx`, `Dialog.css`, `ConfirmDialog.tsx`, `SlideDrawer.tsx`, `BottomSheet.tsx` and `src/stores/dialogStore.ts`; §9.9 against `src/styles/components/console.css`; the §3 file tree's `console.css`, `github.css`, `settings.css` and `session-registry.css` lines | Every other section; the look in a browser, which Harshil checks on his phone |
| 2026-10-10 | The sidebar's look (§5 Sidebar States, §8.1) against `Sidebar/index.tsx`, `SidebarMenu.tsx`, `SidebarHeader.tsx`, `config.ts` and `global.css` `.sidebar-scroll`, after narrowing it to 240px, brightening its names and replacing Chrome's own scrollbar; the built stylesheet checked for the compiled rules | Every other section; the look in a phone or desktop browser, which Harshil checks |
| 2026-10-10 | §5 Sidebar States against `src/components/navigation/Sidebar/index.tsx`, `SidebarHeader.tsx`, `SidebarMenu.tsx`, `SidebarProfile.tsx` and `utils.ts` (66 px, the arrow, the fade, no hover re-open) | Every other section |
| 2026-09-14 | Every token value in §2 against `src/styles/themes/dark.css`, `light.css` and `global.css` (dark surfaces, text, borders, glass, section colours, role tokens, badge tokens, fonts, spacing, radii, shadows, motion); the `src/styles` tree; `theme-init.js`, `ThemeToggle.tsx`, `UserSettingsPanel.tsx`; `AdminLayout.astro` / `AdminLayout.css` (landmarks, orbs, content area); `TopBar.tsx` and `Sidebar/index.tsx` geometry; `utilities.css` reduced-motion block; grep for every class, hook and keyframe named in §6–§9. **Result:** §1, §2.1 (accents), §2.7, §2.11 (spacing/radius/shadow), §3 architecture prose, §4.1, §5 shell and §7.3 hold; the dark palette in §2.2–2.5 was the pre-slate zinc palette and is now corrected; §2.9 type scale, §6.1 extra tokens, §6.3, §6.4 extras, §8.2 and §9 describe a target vocabulary the code never adopted and are labelled as such rather than deleted; the `--theme-violet` mis-declaration was fixed in both theme files. | Contrast ratios for the slate palette; the "67–86 % payload reduction" figure; Phase 3B/7C history |
| 2026-09-20 | §1 "What Was Eliminated" re-measured (five items genuinely gone; inline styles and `location.reload()` are **not** — `.ratchet.json` A6/A7, 6 reload call sites); §2.6 rebuilt as a seven-token table with both theme values, and the violet `data-section` plumbing confirmed **still unwired** (`global.css` and `sections.css` each duplicate the emerald group); §2.11/§6.1 motion tokens confirmed unusable via `var()`; `src/styles` tree re-listed (23 files, `pages/cron.css` added); §6.2 labelled target, with `slideInFromTop` recorded as a dangling animation with no `@keyframes`; §7.3 focus-trap claim corrected (native `<dialog>` ×50; the command palette is a `div` with no trap); §7.4 `progressbar` 0 / `tablist` 3-none-in-chatbot labelled unmet; §8.1 breakpoint table replaced with the one real `lg` breakpoint; §9/§9.8 rephrased (prefixed `--modifier` is shipped, `useFocusTrap`/`modalEnter` are 0). | Contrast ratios for the slate palette (still measured against the retired zinc palette); the "67–86 % payload reduction" figure (no measurement exists in the repo); Phase 3B/7C history |
