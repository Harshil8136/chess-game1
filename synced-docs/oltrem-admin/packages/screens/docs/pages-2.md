---
title: "@oltrem/screens: the pages, Users"
status: living
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/users.tsx, people.tsx, person-access.tsx, person-read.tsx, person-set.tsx, person-list.tsx, person-levels.ts, policy.tsx, forms.tsx, access.tsx]
---

# @oltrem/screens: the pages, Users

> Part of [the @oltrem/screens README](../README.md).

## The pages, continued

The Users and access pages are tabs of one page: Users, Roles, Groups, Locations, Settings; Access
requests and reviews for those who may give roles, Vendor access for Owners and the Vendor (each tab from `may` in `/api/iam/me` via `NavEntry.may`; the API still checks). The sidebar has one
Users row; a page inside a tab keeps it marked (`accessSection`). Before the company exists each
shows "First, name the company" with the form.

| Path | Shows | Reads |
|---|---|---|
| `/people?show=&role=&q=` | The list beside what is pressed (`users-things.tsx`, `/ui/usr.js`). Left: how many, how many need a look, the numbers of Requests, Here now and Access review, the search that answers questions, one role, then who needs a look, everyone else, invited and deactivated, each with their levels as a small picture. Right: **Who reaches what**, a row a role (a press shows its people), then what needs a look with its answers. On a phone the list is the page | `/api/iam/me`, `/api/users/people?limit=200&q=`, `people-held`, `roles`, `invitations?status=pending`, `setup-people`, `requests`, `reviews`, `/api/users/signed-in` |
| `/people/invite` | Left: addresses typed, pasted or from a sheet, a row each with its fault mended or who it is already (`/ui/ivt.js`; a plain box without it). Right: the access of all, or of the row pressed: givable roles with their pages, Locations, Groups, Access ends, Same access as (`sameAccess`, `?like=`); `?role=`, `?turned=`. By email or only links; then what became of each, Copy link, Undo. `?waiting=<id>` or `all`: each link's days, send again, change it | `/api/iam/me`, `roles`, `scopes`, `capabilities`, `bindings`, `groups`, pending invitations, `/api/users/people`, `/api/email/messages` |
| `/people/:id` | The same page with that person at the right (`users-open.tsx`): what needs a look, five fields that open their choices (Role, Group, Locations, Access ends, Signed in), the level editor, devices, changes to the account. A name in the list loads only this part (`/people/:id/open`) and sets the address; back, forward and the arrow keys walk; what is changed waits in the save line while others are looked at. **`/people/:id/account`**: one head for the four pages (`person-pages.tsx`), then a part a line: roles, groups, pages as a picture, the name, look, deactivate | `/api/users/people/:id`, `/api/iam/people/:id`, `bindings?subjectId=&inForce=true`, `overrides`, `capabilities`, `/api/audit/entries?target=` |
| `/people/:id/copy` | Each active user with givable roles this one lacks, with what a press adds; nothing taken away, never the Owner role, never one's own page (`copyFrom`) | `roles`, `scopes`, `bindings`, `/api/users/people?kind=person` |
| `/people/:id/sessions` | Block sign-in (1 hour to Permanently, a reason; never an Owner or oneself) or Unblock; one list: each browser now with Sign out and Sign out later, then earlier ones, one row a browser; **When they leave** (each module's `leaving` list, and "They left": deactivate, then each part's end). Never one's own or an Owner's | `/api/users/people/:id/sessions`, `/api/audit/entries?action=iam.sign-in&target=`; `PATCH .../sessions/:device`, `POST .../block`, `.../unblock`, `/api/<module>/leaving` |
| `/people/:id/activity?about=&before=` | What they did, or Changes to their account, as a list by day, a run of the same one row, Undo on a role added; Older | `/api/audit/entries?actor=` or `?target=` |
| `/people/:id/exceptions`, `/people/:id/see?open=` | 301 to `/people/:id/access` (`open` becomes the area) |  |
| `/people/:id/access/:area?` (`?place=`, `?group=`, `?q=`, `?view=json`) | **Access** as one list: a line of where it comes from, locations and the account's actions; the menu's groups at the side, then Changed, Sensitive and Not in menu; a row a page with its eye (the page on or off), its level (None, View, Edit, Manage), all in one picture above and, opened, each permission as Default, Allowed or Denied, for how long. **One press is one save** (`person-set.tsx`): the fewest of their own changes that make it true (`levelPlan`), what is sensitive asked first and given for 30 days, a page older than what stands saves nothing (`stamp`), Undo in the note. `pa.js` draws the pressed row alone and has the row in a side panel on a phone; without it each press is a form. Server stands server by server (`serversOf`). `personReader`'s `may` says who may give what. **JSON**: their own Allow and Deny as one policy with Format, Copy, Download, live validity, Check and Save, read through `parsePersonPolicy` (Action a name, id, `*`, `area.*` or `*.verb`, wildcards never taking the Owner's or Vendor's own; Resource `loc:*` or a path; only `Ends`; errors by line and column) and `policyChanges`; at most `MAX_POLICY_CHANGES` a save. | `/api/users/people/:id`, `/api/iam/scopes`, `/api/iam/people/:id/access`, `overrides`, `sections`, `capabilities`; JSON also `bindings`, `roles` |
| `/people/signed-in` | A person a line, their half hours on one time line, strange sign-ins first (**Ask**, **It is fine**), Sign out, Sign everyone else out; **Turned away**, each address once, with Invite (`signed-in.tsx`, sheet `td`) | `/api/users/signed-in`, `people/:id/sign-ins/:device/ask`, `/fine`, `people/:id/sign-out`, `sign-out-everyone` |
| `/people/signed-in/history?outcome=&q=&before=` | Sign-in history: search, chips, 50 a page, Download CSV (90 days) | `/api/users/sign-ins`, `.../export?days=90`, `/api/users/export` |
| `/access?new=1&from=&name=` | Roles: one list, opened in place (`GET /access/roles/:id/open`); one Save (`POST /access/roles-make`, `roles-save`) (`roles-things.tsx`, `/ui/rol.*`) | `/api/iam/roles`, `bindings`, `overrides` |
| `/access/settings?s=` | Settings: three levels, then a row a setting, changed in place, one Save (`access-settings.tsx`, `/ui/ast.js`) | `/api/settings/values`, `/api/users/signed-in` |
| `/people/groups` | Each group a row that opens; drag people on, one Save (`groups-things.tsx`, `/ui/grp.js`) | `/api/iam/groups?faces=true` |
