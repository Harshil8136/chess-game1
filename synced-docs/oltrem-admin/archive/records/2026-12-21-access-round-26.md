---
title: "Access round 26: the access map, a person's Overview, a role's page"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 26 spec ACCESS-BUILD.md sections 1, 3, 4, branch r17v2-home]
---

# Access round 26: the access map, a person and a role

**Changed.** One `AccessMap` (`packages/screens/src/access-map.tsx`) draws what someone can do:
a ramp of the primary colour (Manage, Edit, View, hatched Some of it, None), a bar, Find an area, the
All, Manage, Edit and View segments (radios and `:has`, no script; they dim to 28% and never remove
a tile), section cards in the sidebar's groups, tiles with a segment for each permission, and the
special permissions as rose chips. A person's Overview uses it (`PersonAccessMap`, in place of
`AccessGrid`); a role's page uses it (`RoleMap`, new `role-page.tsx`) under the figure strip
(Areas, Manage, Edit, View, Special, People). Both count with `areaCount`.
The role's head has the icon at 52 px, the facts line, Copy as a new role (JSON is a tab); the Owner role
seen by anyone but the Vendor has a Read only pill, one slim note, and no editor (`PartLine` went).
The editor sits below the map for every other role; a tile leads to it.

**Why.** The owner's round 26 spec: one look per job, and the same numbers on both pages.
**Not built.** The person's 64 px ring avatar and back link (the page head already names them once);
Signed in on and Recent activity cards (the Overview reads neither); "Who has it" as a list (the
role's edit view reads no names; the People figure and Assigned to remain). Users list: see below.
**Sheet.** `/ui/am.css` (7 KiB); app.css did not grow. **Checked.** Tests in screens, core-ui and the
template; `pnpm verify` parts named in the commit. P2968-P2974.

**Users list (section 2).** `people-list.tsx` (new) draws it: the figure strip (3 a row on a phone,
`ui-amul-fst`), an invite row in place that posts the existing `/people/invite` form (role
`required`, the roles `givable` offers, so no Owner unless allowed; `from=people` returns to Users),
the table with named columns and a fingerprint (one cell a person's area, from the roles already
read and one capabilities read: no query a person), one segment Everyone, Active, Invited, Off, and a
side column of Roles and Waiting on you (reviews due: open within 7 days). `UsersList` moved there;
the old links went. `am.css` 13 KiB. Tests `people-list.test.ts`. P2975-P2984.
