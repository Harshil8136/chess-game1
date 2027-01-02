---
title: "@oltrem/screens: the pages, access, integrations, email, backups, status"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/access.tsx, pages.tsx, backups.tsx, checkup.tsx]
---

# @oltrem/screens: the pages, access, integrations, email, backups, status

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

| Path | Shows | Reads |
| --- | --- | --- |
| `/people/places` | Like Groups: who works at each and from above, what waits, where it stands; drag, move with who gains or loses, one Save (`places-things.tsx`, `/ui/loc.*`) | `/api/iam/scopes`, `/api/<id>/here` |
| `/access/roles/new?from=&name=`, `/access/roles/:id?view=` | Tabs Permissions, **Assigned to** (`?view=holders`: holders, Rank with Move up and down, Remove only for a role never given) and **Policy JSON** (`?view=json`: the role by names, Owner as `*`, with Copy and Import). The editor: the name; for a new role Start from Nothing, Viewer, Member, Admin or Copy of a role (`from=template:see\|do\|manage`, `role:<id>`; only Admin gets the audit log, alerts, backups and the rest of `BACK_OFFICE`); a row per module with "N of M" and None, View, Edit, Manage chips (each holding the one before; "Custom" when none fits; never the Owner's or Vendor's own), opening to its permissions with `area.thing.verb`, Copy; Find a module and Set all shown to a level; on the Owner role only, Special permissions (the Owner's own; never Vendor-only); "Views 6 modules, edits 3" on top; Save bar on change. The Owner role is the Vendor's to change | `/api/iam/roles/:id`, `roles`, `capabilities`, `me`; on Assigned to `bindings?roleId=&inForce=true`, `groups`, `people` |
| `/access/mine` | Your account, You: the name, saved in place; **What you may do**, a tile for each menu row (`reachOf`); turn a role on for 1 to 12 hours; Ask for more (how long, why) and what waits; **Where you are signed in** (`#sign-ins`), one line for each browser, "Also used from …" in the attention colour, Sign out (`POST /access/mine/sign-ins/:ids/end`), Sign out the others, Report a sign-in, and with `?was=<device>` **Was this you?**; **What you did**, 30 days, at `?did=30d` | `/api/iam/me?reach=1`, `me/options`, `me/grants`, `me/requests`, `me/devices`, `/api/audit/mine`; `PATCH /api/users/me/profile`; `POST /api/iam/me/sign-ins/report` |
| `/access/decisions` | Access requests and the open review on one page: Give for a time, No, Undo; last use, Keep the ones in use, Finish (`access-requests.tsx`, sheet `rq`) | `/api/iam/requests`, `approvals`, `reviews`, `people`, `roles`, `scopes` |
| `/access/groups/:id` | Members with Take out; Add members (never oneself; `membersRefusal` says who was not added); its roles; Rename or remove (only if it never held a role) | `/api/iam/groups/:id`, `bindings`, `roles`, `scopes`, `people` |
| `/access/vendor` | `vendor-door.tsx`: shut, or open until a time with Shut it now; a reason and three lengths to open it; 90 days of visits from the audit log (reason, length, changes); the rule, widening asked first. The Vendor reads it without the choices, with its accounts | `/api/iam/tenant`, `me`, `vendors`, `/api/audit/entries?kind=vendor` |
| `/providers` | The portal’s parts and the services, a line from each part to what it uses (`wiring*.tsx`); one opened stands beside. `?view=browse` is Add a service (`add-wall.tsx`): every mark by job, `q` searches, `job`/`kind` picks a group; `/add/:definition` opens one beside, like any module’s page that names a `service` (`service-panel.tsx`) | `/api/providers/instances?elsewhere=1`, `definitions`, each module’s `/flow` |
| `/providers/:id` | What it does, sees and did (`connection-does.tsx`); the key box first when the key is wrong | `/api/providers/instances/:id`, `/probe`, `/api/automations/using` |
| `/access/keys`, `/access/keys/:id` | The keys (`keys-list.tsx`), one opened beside them: Control (gates, `keys-gates.tsx`, or rows, `?answer=`), Activity, Set up; New key at `/access/keys/new` | `/api/iam/keys`, `/api/health/requests` |
| `/email?state=` | Delivery log: 14-day figures, latest messages (whom, subject, outcome; Retrying with "Last try: …"), state chips with counts, a 14-day chart with its table; **Campaigns today** for campaign readers; **Provider allowance** per provider beside the portal's own counts | `/api/email/messages`, `stats`, `usage`, `/api/campaigns/room`, `/api/campaigns/campaigns?status=sending` |
| `/backup` | One answer drawn two ways (`backups.tsx`): the days behind each other (`backups-back.js`) or a ring with a handle (`backups-ring.js`); both say what going back undoes, all nights, and how it is kept safe | `/backup/model`, `/api/backup/restore` |
| `/github` | What runs, each release and its notes | `/api/github/status`, `runs` |
| `/health` | A band in the worst state's colour; one row per check, worst first, problems open (what to do, fix page, Check again, Turn off); a check unseen 30 minutes warns; budgets; a narrow Cloudflare key's steps | `/api/health/checks`, `budgets` |
| `/health/checkup` | Connections, for Integrations readers: failing ones as cards with their key field, the others by answer time | `/api/providers/checkup` |

**The access map** (round 26, `src/access-map.tsx`, sheet `am`). A
person's Overview (`PersonAccessMap`, from the access check) and a role's Permissions (`RoleMap`,
from the role's list) draw one component, `AccessMap`, and count with one function, `areaCount`, so
a person holding only a role reads the role's numbers. A tile is an area: a segment for each plain
permission, its level word, and its count; special permissions are not counted and show once as rose
chips. The level segments are radios and `:has`, no script: they dim the other tiles to 28% and never
remove one; Find an area hides, as every find box does. A role's head (`src/role-page.tsx`) holds its
icon, the facts line, Copy as a new role, JSON and, for the Owner role seen by anyone but the Vendor,
a Read only pill and one slim note; the editor follows the map and is absent for that role.
