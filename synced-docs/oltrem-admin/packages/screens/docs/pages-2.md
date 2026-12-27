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

The Users and access pages are tabs of one page, Users: Users, Roles, Groups, Locations, and Access
requests and Access reviews for those who may give roles, Vendor access for Owners and the Vendor
(each tab from `may` in `/api/iam/me` via `NavEntry.may`; the API still checks). The sidebar has one
Users row; a page inside a tab keeps it marked (`accessSection`). Before the company exists each
shows "First, name the company" with the form.

| Path | Shows | Reads |
| --- | --- | --- |
| `/people?show=&role=&q=` | A small **Invite** beside the heading; search over name, email, role (an exact email opens that user); chips Everyone, Active, Deactivated, Invited with counts, Blocked while anyone is, one per role, **Signed in today** and **Not used lately** (`UNUSED_DAYS` 45) while they hold someone; "N access requests wait for you" with Review; two-line rows (initials, name, email, direct roles in words with "until", last sign-in; a state only for Blocked or Deactivated). Invited lists invitations with Send again (`POST /people/invitations/:id/again`, emailed or shown once) and Revoke (asked first). Download CSV for people managers | `/api/iam/me`, `/api/users/people?limit=200&q=`, `/api/iam/bindings?subjectKind=principal&inForce=true`, `roles`, `invitations?status=pending`, `setup-people`, `/api/users/signed-in?probe=1`, pending requests and approvals |
| `/people/invite` | "Same access as" chips (`sameAccess`, `?like=`): their highest givable role and place chosen, others named for later (one role an invitation). Addresses by line or comma (50); givable roles as cards with what each allows ("Views 25 modules, edits 19.") and how many hold it (the Owner role for the Vendor and Owners only); the place folded; Access ends (none, 8 hours to 90 days); whether to email links; Send invitations | `/api/iam/me`, `roles`, `scopes`, `capabilities`, `bindings`, pending invitations, `/api/users/people` |
| `/people/:id` | Name and email as the heading, one plain strip of facts (`RecordHead plain`: state as a dot and a word, roles as links, last sign-in, member since) and record tabs (`PersonHead`, `Tabs` with `ui-tabs-record`): Overview, Permissions, Sessions, Activity. Numbered `Card`s with Account in a rail from 1024 px: **1 Roles** (Change role and Remove role in dialogs, **Add role**, **Copy access**; role cards show "Gains N" green and "Loses N" red against everything held, `compareOf`, `roleDiff`); **2 Permissions** (areas by level, each `AreaFace`: icon, name, their own "N Allowed", "N Denied" under it (`ownByArea`), level, "X of Y", to Permissions; totals in one line; nothing as one closing line); **Account** (display name, Deactivate or Reactivate) | `/api/users/people/:id`, `/api/iam/bindings?subjectId=&inForce=true`, `roles`, `scopes`, `overrides`, `capabilities`, `people/:id/access` |
| `/people/:id/copy` | Each active user with givable roles this one lacks, with what a press adds; nothing taken away, never the Owner role, never one's own page (`copyFrom`) | `roles`, `scopes`, `bindings`, `/api/users/people?kind=person` |
| `/people/:id/sessions` | Block sign-in (1 hour to Permanently, a reason; never an Owner or oneself) or Unblock; active sessions by browser with Set end time and End session (dialogs) and Sign out everywhere; past sessions from the audit log, one row a browser; **When they leave** (each module's `leaving` list, and "They left": deactivate, then each part's end). Never one's own or an Owner's | `/api/users/people/:id/sessions`, `/api/audit/entries?action=iam.sign-in&target=`; `PATCH .../sessions/:device`, `POST .../block`, `.../unblock`, `/api/<module>/leaving` |
| `/people/:id/activity?about=&before=` | What they did, or Changes to their account, as a plain-words timeline with who, browser and refusal reasons; Older | `/api/audit/entries?actor=` or `?target=` |
| `/people/:id/exceptions`, `/people/:id/see?open=` | 301 to `/people/:id/access` (`open` becomes the area) | |
| `/people/:id/access/:area?` (`?place=`, `?group=`, `?q=`, `?view=json`) | **Access** as one list: a line of where it comes from, locations and the account's actions; the menu's groups at the side, then Changed, Sensitive and Not in menu; a row a page with its eye (the page on or off), its level as one bar (None, View, Edit, Manage) and, opened, each permission as Default, Allowed or Denied, for how long. **One press is one save** (`person-set.tsx`): the fewest of their own changes that make it true (`levelPlan`), what is sensitive asked first and given for 30 days, a page older than what stands saves nothing (`stamp`), Undo in the note. `pa.js` draws the pressed row alone and has the row in a side panel on a phone; without it each press is a form. Server stands server by server (`serversOf`). `personReader`'s `may` says who may give what. **JSON**: their own Allow and Deny as one policy with Format, Copy, Download, live validity, Check and Save, read through `parsePersonPolicy` (Action a name, id, `*`, `area.*` or `*.verb`, wildcards never taking the Owner's or Vendor's own; Resource `loc:*` or a path; only `Ends`; errors by line and column) and `policyChanges`; at most `MAX_POLICY_CHANGES` a save. | `/api/users/people/:id`, `/api/iam/scopes`, `/api/iam/people/:id/access`, `overrides`, `sections`, `capabilities`; JSON also `bindings`, `roles` |
| `/people/signed-in` | A person a line, their half hours on one time line, strange sign-ins first (**Ask**, **It is fine**), Sign out, Sign everyone else out; **Turned away**, each address once, with Invite (`signed-in.tsx`, sheet `td`) | `/api/users/signed-in`, `people/:id/sign-ins/:device/ask`, `/fine`, `people/:id/sign-out`, `sign-out-everyone` |
| `/people/signed-in/history?outcome=&q=&before=` | Sign-in history: search, chips, 50 a page, Download CSV (90 days) | `/api/users/sign-ins`, `.../export?days=90`, `/api/users/export` |
| `/access` | Roles: **Create role**; each role's modules, permission count and holders | `/api/iam/me`, `roles`, `bindings?inForce=true` |
| `/people/groups` | Groups as shelves; a person may be in several, one Save, Undo (`access-groups.tsx`, sheet `gsh`) | `/api/iam/groups?faces=true` |
