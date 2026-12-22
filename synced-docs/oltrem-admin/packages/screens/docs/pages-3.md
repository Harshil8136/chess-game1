---
title: "@oltrem/screens: the pages, access, integrations, email, backups, status"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/access.tsx, pages.tsx, backups.tsx, checkup.tsx, names.ts]
---

# @oltrem/screens: the pages, access, integrations, email, backups, status

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

| Path | Shows | Reads |
| --- | --- | --- |
| `/access/places` | Locations as a tree with Add location; Change renames or removes one (`POST /access/places/:id/rename`, `/remove`; refused with locations inside, a role ever given there, or a sibling's name) | `/api/iam/scopes`, `PATCH`, `DELETE /api/iam/scopes/:id` |
| `/access/roles/new?from=&name=`, `/access/roles/:id?view=` | Tabs Permissions, **Assigned to** (`?view=holders`: holders, Rank with Move up and down, Remove only for a role never given) and **Policy JSON** (`?view=json`: the role by names, Owner as `*`, with Copy and Import). The editor: the name; for a new role Start from Nothing, Viewer, Member, Admin or Copy of a role (`from=template:see\|do\|manage`, `role:<id>`; only Admin gets the audit log, alerts, backups and the rest of `BACK_OFFICE`); a row per module (`names.ts`) with "N of M" and None, View, Edit, Manage chips (each holding the one before; "Custom" when none fits; never the Owner's or Vendor's own), opening to its permissions with `area.thing.verb` and Copy; Find a module and Set all shown to a level; on the Owner role only, Special permissions (the Owner's own; never Vendor-only); "Views 6 modules, edits 3" on top; Save bar on change. Without the script the server works out the level. The Owner role is the Vendor's to change | `/api/iam/roles/:id`, `roles`, `capabilities`, `me`; on Assigned to `bindings?roleId=&inForce=true`, `groups`, `people` |
| `/access/mine` | Your account, You: the name, saved in place; **What you may do**, a tile for each menu row (`reachOf`); turn a role on for 1 to 12 hours; Ask for more (how long, why) and what waits; **Where you are signed in** (`#sign-ins`), one line for each browser, "Also used from …" in the attention colour, Sign out (`POST /access/mine/sign-ins/:ids/end`), Sign out the others, Report a sign-in; **What you did**, 30 days, at `?did=30d` | `/api/iam/me?reach=1`, `me/options`, `me/grants`, `me/requests`, `me/devices`, `/api/audit/mine`; `PATCH /api/users/me/profile`; `POST /api/iam/me/sign-ins/report` |
| `/access/decisions` | Open requests and approvals with Approve and a quiet Refuse | `/api/iam/requests`, `approvals`, `people`, `roles`, `scopes` |
| `/access/reviews` | Reviews (open, past due, closed) and Start one at a place | `/api/iam/reviews`, `people`, `roles`, `scopes` |
| `/access/reviews/:id` | Place, counts, each grant with Keep and Remove, Close (asked first) once all are decided | `/api/iam/reviews/:id`, `groups`, `people`, `roles`, `scopes` |
| `/access/groups/new`, `/access/groups/:id` | Members with Take out (asked first); Add members ticked or typed (never oneself; each tried, "2 added, 1 not" with why, `membersRefusal`); roles with Change and Remove; Give the group a role; Rename or remove, folded (remove only if it never held a role) | `/api/iam/groups/:id`, `bindings`, `roles`, `scopes`, `people?active=true&kind=person` |
| `/access/vendor` | How the Vendor may enter (any time, a window, incidents only), an Owner's pick; the open window with Close it now, or open one for 1 to 12 hours; for a Vendor, Vendor accounts with Switch off or on (not one's own) and Add | `/api/iam/tenant`, `/api/iam/me`, `/api/iam/vendors` |
| `/providers?job=` | One list by job, the working ones first with each service's marks and last checks as bars, then what the portal can also do; beside it the job picked: its services, or what it gives and the services to connect; Check now asks all (`POST /providers/check`). `?view=browse` is the catalogue | `/api/providers/instances?also=1`, `definitions`, `/api/email/usage` |
| `/providers/add/:definition` | Where to make the key, then its fields | `/api/providers/definitions` |
| `/providers/:id` | State, key (never shown), last check, last failure, actions, Ready to send, the provider's steps folded; the test and fields to paste again; a new key (`POST /providers/:id/key`) is probed at once | `/api/providers/instances/:id`, `/probe` |
| `/email?state=` | Delivery log: 14-day figures, latest messages (whom, subject, outcome; Retrying with "Last try: …"), state chips with counts, a 14-day chart with its table; **Campaigns today** for campaign readers; **Provider allowance** per provider beside the portal's own counts | `/api/email/messages`, `stats`, `usage`, `/api/campaigns/room`, `/api/campaigns/campaigns?status=sending` |
| `/backup` | Database and Files as ticked rows (Database untickable while the copy cannot run), Keep these for the nightly copy, Back up now, what a copy waits for with each fix (an account or database not named opens its setting), the newest run's steps (refreshed every 5 s), figures, every run; Your databases' own backups (Supabase and Neon, with a key) | `/api/backup/status`, `runs`, `/api/data/backups` |
| `/github` | Kit version, a newer release and how it arrives (the fleet, or `pnpm exec oltrem upgrade` and `npm run deploy`), deploys from GitHub, a computer and the fleet | `/api/github/status`, `runs` |
| `/health` | A band in the worst state's colour; one row per check, worst first, problems open (what to do, fix page, Check again, Turn off); a check unseen 30 minutes warns; budgets; a narrow Cloudflare key's steps | `/api/health/checks`, `budgets` |
| `/health/checkup` | Checkup, for Integrations readers: counts, Check every connection now, every outside connection failing first (logo, kind, last words, a retiring API's day, what fixed itself), Open on its part's page | `/api/providers/checkup` |

**The access map** (round 26, `src/access-map.tsx`; its rules are the lazy sheet `/ui/am.css`). A
person's Overview (`PersonAccessMap`, from the access check) and a role's Permissions (`RoleMap`,
from the role's list) draw one component, `AccessMap`, and count with one function, `areaCount`, so
a person holding only a role reads the role's numbers. A tile is an area: a segment for each plain
permission, its level word, and its count; special permissions are not counted and show once as rose
chips. The level segments are radios and `:has`, no script: they dim the other tiles to 28% and never
remove one; Find an area hides, as every find box does. A role's head (`src/role-page.tsx`) holds its
icon, the facts line, Copy as a new role, JSON and, for the Owner role seen by anyone but the Vendor,
a Read only pill and one slim note; the editor follows the map and is absent for that role.
