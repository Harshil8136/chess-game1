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
| `/people/places` | Locations as a tree of faces, the pressed one beside it: add inside, rename, remove, move its people out (`access-places.tsx`, sheet `pl`) | `/api/iam/scopes`, `/:id/move-people` |
| `/access/roles/new?from=&name=`, `/access/roles/:id?view=` | Tabs Permissions, **Assigned to** (`?view=holders`: holders, Rank with Move up and down, Remove only for a role never given) and **Policy JSON** (`?view=json`: the role by names, Owner as `*`, with Copy and Import). The editor: the name; for a new role Start from Nothing, Viewer, Member, Admin or Copy of a role (`from=template:see\|do\|manage`, `role:<id>`; only Admin gets the audit log, alerts, backups and the rest of `BACK_OFFICE`); a row per module (`names.ts`) with "N of M" and None, View, Edit, Manage chips (each holding the one before; "Custom" when none fits; never the Owner's or Vendor's own), opening to its permissions with `area.thing.verb` and Copy; Find a module and Set all shown to a level; on the Owner role only, Special permissions (the Owner's own; never Vendor-only); "Views 6 modules, edits 3" on top; Save bar on change. Without the script the server works out the level. The Owner role is the Vendor's to change | `/api/iam/roles/:id`, `roles`, `capabilities`, `me`; on Assigned to `bindings?roleId=&inForce=true`, `groups`, `people` |
| `/access/mine` | Your account, You: the name, saved in place; **What you may do**, a tile for each menu row (`reachOf`); turn a role on for 1 to 12 hours; Ask for more (how long, why) and what waits; **Where you are signed in** (`#sign-ins`), one line for each browser, "Also used from …" in the attention colour, Sign out (`POST /access/mine/sign-ins/:ids/end`), Sign out the others, Report a sign-in, and with `?was=<device>` **Was this you?**; **What you did**, 30 days, at `?did=30d` | `/api/iam/me?reach=1`, `me/options`, `me/grants`, `me/requests`, `me/devices`, `/api/audit/mine`; `PATCH /api/users/me/profile`; `POST /api/iam/me/sign-ins/report` |
| `/access/decisions` | Access requests and the open review on one page: Give for a time, No, Undo; last use, Keep the ones in use, Finish (`access-requests.tsx`, sheet `rq`) | `/api/iam/requests`, `approvals`, `reviews`, `people`, `roles`, `scopes` |
| `/access/groups/:id` | Members with Take out; Add members (never oneself; `membersRefusal` says who was not added); its roles; Rename or remove (only if it never held a role) | `/api/iam/groups/:id`, `bindings`, `roles`, `scopes`, `people` |
| `/access/vendor` | `vendor-door.tsx`: shut, or open until a time with Shut it now; a reason and three lengths to open it; 90 days of visits from the audit log (reason, length, changes); the rule, widening asked first. The Vendor reads it without the choices, with its accounts | `/api/iam/tenant`, `me`, `vendors`, `/api/audit/entries?kind=vendor` |
| `/providers?job=` | One list by job, the working ones first with each service's marks and last checks as bars, then what the portal can also do; beside it the job picked: its services, or what it gives and the services to connect; Check now asks all (`POST /providers/check`). `?view=browse` is the catalogue | `/api/providers/instances?also=1`, `definitions`, `/api/email/usage` |
| `/providers/add/:definition` | Where to make the key, then its fields | `/api/providers/definitions` |
| `/providers/:id` | State, key (never shown), last check, last failure, actions, Ready to send, the provider's steps folded; the test and fields to paste again; a new key (`POST /providers/:id/key`) is probed at once | `/api/providers/instances/:id`, `/probe` |
| `/email?state=` | Delivery log: 14-day figures, latest messages (whom, subject, outcome; Retrying with "Last try: …"), state chips with counts, a 14-day chart with its table; **Campaigns today** for campaign readers; **Provider allowance** per provider beside the portal's own counts | `/api/email/messages`, `stats`, `usage`, `/api/campaigns/room`, `/api/campaigns/campaigns?status=sending` |
| `/backup` | The nights as bars, the picked one's steps, Bring back; Tonight's switches; where copies go; whether one opens; Your databases' own backups (`backups.tsx`, `backup-nights.tsx`, sheet `bu`) | `/api/backup/status`, `runs`, `/api/data/backups` |
| `/github` | Kit version, a newer release, deploys from GitHub, a computer and the fleet | `/api/github/status`, `runs` |
| `/health` | A band in the worst state's colour; one row per check, worst first, problems open (what to do, fix page, Check again, Turn off); a check unseen 30 minutes warns; budgets; a narrow Cloudflare key's steps | `/api/health/checks`, `budgets` |
| `/health/checkup` | Checkup, for Integrations readers: counts, Check every connection now, failing ones first (last words, a retiring API's day, what fixed itself) | `/api/providers/checkup` |

**The access map** (round 26, `src/access-map.tsx`; its rules are the lazy sheet `/ui/am.css`). A
person's Overview (`PersonAccessMap`, from the access check) and a role's Permissions (`RoleMap`,
from the role's list) draw one component, `AccessMap`, and count with one function, `areaCount`, so
a person holding only a role reads the role's numbers. A tile is an area: a segment for each plain
permission, its level word, and its count; special permissions are not counted and show once as rose
chips. The level segments are radios and `:has`, no script: they dim the other tiles to 28% and never
remove one; Find an area hides, as every find box does. A role's head (`src/role-page.tsx`) holds its
icon, the facts line, Copy as a new role, JSON and, for the Owner role seen by anyone but the Vendor,
a Read only pill and one slim note; the editor follows the map and is absent for that role.
