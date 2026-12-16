---
title: "@oltrem/screens: the pages, Users"
status: living
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/users.tsx, people.tsx, person-perms.tsx, policy.tsx, forms.tsx, access.tsx]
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
| `/people/:id/access/:area?` (`?place=`, `?show=on\|off\|changed`, `?view=json`) | **Access**: a card of where access comes from (roles, their own Allowed and Denied) with Copy access from, Sign out everywhere, Pause sign-in and Deactivate in one column; the **Areas** card (List or JSON switch, location chips, every area by sidebar group with its level); and the chosen area's page, side by side from 64 rem, on a phone the areas or the one area. The page lists the area's permissions with a result (On, Off, On added, Off denied); filters All, On, Off, Changed; where saveable a Default, Allowed or Denied control (`choices` in `person-perms.tsx`: the Vendor's own by the Vendor; the Owner's own on an Owner; an Owner's Users and access only Allowed unless the Vendor), and Save shows once a pick differs (`data-was`, theme.css). Save posts to the same address and comes back to the area. **JSON**: their own Allow and Deny as one policy with Format, Copy, Download, live validity, Check and Save (`POST /people/:id/see/policy`, `intent=check\|save`), read through `parsePersonPolicy` (Allow or Deny; Action a name, id, `*`, `area.*` or `*.verb`, wildcards never taking the Owner's or Vendor's own; Resource `loc:*` or a path; only `Ends`; errors by line and column) and `policyChanges` ("Adds N Allow, adds N Deny, ends N"); at most `MAX_POLICY_CHANGES` (12) a save, new rules made before old ones end. | `/api/users/people/:id`, `/api/iam/scopes`, `/api/iam/people/:id/access`, `overrides`; JSON also `bindings`, `roles`, `capabilities` |
| `/people/signed-in?show=` | Signed in today (a Users tab for session managers): chips Everyone today, New browser or country, Unusual (two countries within an hour); each person's sign-ins (browser, country, time, mark) with Sign out; refused addresses; **Sign everyone else out** for an Owner or the Vendor | `/api/users/signed-in`; `POST /api/users/people/:id/sign-out`, `/api/users/sign-out-everyone` |
| `/people/signed-in/history?outcome=&q=&before=` | Sign-in history: search, chips Today, All, Signed in, Refused; 50 a page; Download CSV (90 days) | `/api/users/sign-ins`, `.../export?days=90`, `/api/users/export` |
| `/access` | Roles: **Create role**; each role with its modules, permission count and holders; "How permissions work" folded | `/api/iam/me`, `roles`, `bindings?inForce=true` |
| `/access/groups` | Groups with member counts; Create group | `/api/iam/groups` |
