---
title: "Look choices: sidebar icon colour, density, text size"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit]
---

# Look choices: sidebar icon colour, density, text size

**Why.** The owner, 5 Dec, after the [modern look](2026-12-05-modern-look.md) made the sidebar icons
grey: "why did sidebar color less?", then asked which look options people could pick in Settings.

**What changed.** A look gains three parts after the icon style:
`palette.pattern.icons.ink.density.size`. Older two- and three-part looks still read, with the new
parts at their defaults.

| Choice | Picks | Default | How |
|---|---|---|---|
| Sidebar icons | Coloured, Grey | Coloured (again) | Grey adds the row's grey to the icons |
| Density | Comfortable, Compact | Comfortable | table rows 40 or 34 px where a mouse points; a finger keeps 44 |
| Text size | Normal, Small, Large | Normal | the page's zoom, 0.9 or 1.12 |

Each person picks on the Look page; an Owner or the Vendor sets everyone's in Settings, Colours for
everyone. `settings.look` takes up to six parts, 64 characters. Table rows now read the density
variable (`--spacing-row-h`) and the tick boxes shrink to 32 px where a mouse points: before, the
44 px tick kept every row at 44 px, so the modern look's 40 px rows never showed.

**Kept with the account.** The owner then asked that an authorised person see and edit each
person's choices from Users and access, with a default for every one. Migration `0127_users_look.sql`
adds `users_profiles.look`; the Look page saves it there (and in the device's cookie), so it follows
the person to every device. Their page in Users and access gains a Look card (`users.manage`):
their pick, or "They use the portal's look", with Save look and Back to the portal's look. The order
is the person's own look, then the device's cookie, then everyone's (Settings), then the kit's
default for each part. The frame reads it with the unread count in one statement
(`GET /api/users/me/frame`), so no page pays another query. Light or dark stays per device.

**Checked.** `pnpm verify` (see the commit). The Look page at 390 px; Contacts at 1440 px comfortable
(40 px rows) and compact (34 px); Contacts at 390 px small and large (no sideways scroll). Phone
tests P1520, P1523. Not checked: a real phone, Mail's pages.
