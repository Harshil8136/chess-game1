---
title: "Users and access: own Allow and Deny on the areas, a plain record head"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit]
---

# Users and access: own Allow and Deny on the areas, a plain record head

**Asked.** The owner, 10 Dec, with a picture of a person's "Direct Allow and Deny" card (one row
per permission, each "Area, Allowed at the whole company, no end date" and End): "fix this big
blob of ugly looking feature … integrate on existing system of Permissions, what they can do,
area by area", then redesign Users and access where needed so it never happens again. Earlier
the same day, of the person's head: "not well and mis aligned".

**Changed.**

- A person's Overview has no Direct Allow and Deny card. Its Permissions card says the totals
  once ("Their own Allow and Deny: 7 Allowed, 1 Denied. A Deny always wins.") and each area
  carries its own under its name ("3 Allowed", "1 Denied"; `ownByArea`, ended ones not counted).
  Its button is Change permissions for whoever may change them. Their Permissions page marks the
  same areas; each permission still says where it comes from and changes with Inherit, Allow or
  Deny, so ending one is Inherit and Save. The old end address still works.
- The record head of a person and of a group is one plain strip (`RecordHead plain`): no tinted
  box, icon or colour a fact, a hairline between cells, two to a row on a phone.
- On a phone an area's "X of Y" sits under its name, so names no longer break ("Booking s" at
  360 px) and the level keeps its column.
- Pending invitations: Cancel invitation is a quiet button that asks first, not a red one a row;
  the section's note is one line.
- A group's member who is deactivated says so under the address, which no longer shrinks to
  "luis.m…".

**Checked.** Screens tests (the own marks, none when none, ended not counted, the plain head) and
the template's walk-through (marks on the Overview, ends through the Permissions page's ids);
pages captured at 360, 390 and 1440 px, dark; `pnpm verify`. Phone tests P1774-P1776.
