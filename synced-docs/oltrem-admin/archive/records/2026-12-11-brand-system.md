---
title: "The brand system: a logo CDN, a Branding page, colours that follow the logo"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [the commit that adds packages/brand]
---

# The brand system: a logo CDN, a Branding page, colours that follow the logo

**Changed.** A new Worker, `@oltrem/brand`, serves the logo kit from R2 and each portal's chosen
logo and colours (Prism Ring, concept 47, by default). Portals read the choice at render time for
their favicon, home-screen icons, app manifest, sidebar tile and main colours; the Vendor changes
it on Settings, Branding, for one portal, Oltrem's default or all portals, with history and
Restore. **Why.** The owner's brand system of 11 Dec: one logo kit, every file type, everywhere.

**Before → after.**

| | Before | After |
|---|---|---|
| A portal's icon | Initials or the Owner's own picture | The brand logo while the Owner sets none of their own |
| Colours | The kit's palette or a person's look | The logo's colours when Auto theme is on and they reach 3:1 |
| Changing the brand | Not possible | One press on Branding, on every portal within 5 minutes |

**Choices.** A change is a request signed with the Vendor's key that can only set a choice,
instead of a Cloudflare token that could write the whole namespace. The browser caches the theme
through the page, not localStorage (no flash, no script).

**Checked.** `pnpm verify` (in the commit message); phone tests P1880-P1884. On his yes (13:27Z) the
bucket, the KV namespace, the Worker at brand.oltrem.com and its key were made through the
Cloudflare API, and both settings were saved in the one portal. Not checked: an answer from the
live address (this machine cannot reach it), and any logo, since the kit was not uploaded yet.

**Later the same day (his ask).** Logo management lives only in the Vendor's own portal: the
Branding page, its Settings row and its routes exist only where `settings.brand_key` is set, and
there the Vendor names any portal by its address. Client portals keep `settings.brand_cdn`, so they
still show their logo and colours. The key was rotated into the Vendor's portal alone.

**Branding rebuilt (his ask, 16:24Z: "looks terrible", rethink it).** Branding is its own sidebar
row with four tabs: an overview (a live portal in light and dark, where the logo shows, its colours),
Logos (search, family chips, a gallery; each logo has a page with every file grouped, Open and Copy
link, and one Apply step), Portals (Change, Reset, add one by address, reset all behind a dialog)
and History (Restore, Undo the last change). Motion only there, off under reduced motion. Found on
the way: since the CDN listed every kit file (@2x, PDF), a portal refused the whole theme and showed
no CDN logo; a theme now keeps the files it knows. Checked locally against the real CDN Worker on a
stand-in kit, 390 and 1440 px, light and dark; one Apply went through to the local CDN.
