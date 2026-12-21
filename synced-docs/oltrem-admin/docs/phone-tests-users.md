---
title: "Phone tests owed: Users and access"
status: living
owner: vendor
last_verified: 2026-11-22
sources: [docs/phone-tests.md, which held the older lines until 2026-11-14; archive/records/2026-11-22-email-settings-compose-role-editor.md; the records each line links]
---

# Phone tests owed: Users and access

> **In plain words.** Phone tests still owed on the Users and access pages. A passed or failed line
> moves to [Phone tests owed](phone-tests.md) with the date.

Owed from before 2026-11-26: [the archived list](../archive/phone-tests/phone-tests-users.md).

## Owed

From [record](../archive/records/2026-12-01-someone-leaves.md):

| # | Open | You should see |
|---|---|---|
| P1143 | Another person's Sessions page | When they leave: each item "ends with the press" or "close by hand" |
| P1144 | They left, then End their access | Account off, sessions gone, their file links end; the rest stays listed |

Older rows (20 to 25 November): [archive](../archive/phone-tests/phone-tests-users.md).

From [screens](../packages/screens/README.md):

| # | Open | You should see |
|---|---|---|
| P549 | Users and access, Settings (then System, Settings) | Options in a card, then settings in a card headed Settings (System: one card per part, Alerts, Status, Backups), Set up under them |
| P574 | System, Audit log: pick Refused, on a phone and on a computer | No Name these filters field above the list; Filters shows 1; open it: Save view among the filters, which asks the name in a dialog |

### API keys made safer, webhook replay, 26 November

From [record](../archive/records/2026-11-26-api-keys-safer-retries-replay.md):

| # | Open | You should see |
|---|---|---|
| P997 | Recent sign-in window on; wait past it, make a key | It asks you to sign in again |
| P1142 | How to use: Retries and caching, then Errors | Four lines, a cURL call with Idempotency-Key; a 409 row ([record](../archive/records/2026-12-01-api-retries-and-caching.md)) |

### One look per job on a person's page, 2 December

From [record](../archive/records/2026-12-02-one-look-per-job.md):

| # | Open | You should see |
|---|---|---|
| P1172 | Open a user, computer then phone | Tabs parted by lines, the open one underlined; one card: avatar, name, four facts, tabs at its foot; What they can do by sidebar group |
| P1173 | Their Permissions on a computer | One even list (icon, name, level, "2 of 9", arrow) beside What they have; List or JSON top right; no tiles, bars or pills |
| P1174 | The same on a phone | One column, the list first, What they have under it; no name cut short |
| P1175 | Open Email, pick Allow on one row | A blue dot at the row's left edge; Access ends and Save changes at the card's foot; no Deny tick |
| P1176 | Pick Deny on another row, then set both back | "Yes, deny what I picked" appears; set back, Save goes away |
| P1177 | JSON at the top right, then their Overview | Their own policy, List and JSON last in its tools; What they can do in the same rows |

### API keys redesign, round 14, 19 December

From [record](../archive/records/2026-12-19-api-keys-round-14.md):

| # | Open | You should see |
|---|---|---|
| P2436 | API keys, computer then phone | Status chips with counts; each key: app mark, status, what it reaches, calls, ends, grade |
| P2437 | Tick two keys | A bar: Pause, Resume, Set end day |
| P2438 | New key: Your own program, Next | Three steps; only the role's sections; "So far" card fills |
| P2439 | Create key | The key once, Copy, a cURL call; never shown again |
| P2440 | A key's Overview | What it can do, use today, health, last 24 hours |
| P2441 | Access: set one section to View | Saved; In plain words changes |
| P2442 | Safety: Strict, then a limit | Says Strict; limit opens centred, outside cancels |
| P2443 | Requests, then 7 days | Calls, refusals and slow calls; Live; a row opens its detail |
| P2444 | History | Visits by day; settings changes named |
| P2445 | Rotate, 1 day | New key once; the old works a day; "End it now" |
| P2446 | Report a leak | New secret, key paused, AI sign-ins end |
| P2447 | Setup tab | Steps for its app, the key masked |

### Users and access, the whole section, 3 December

From [record](../archive/records/2026-12-03-framed-desktop.md):

| # | Open | You should see |
|---|---|---|
| P1331 | Users, Roles, Locations on a computer | Invite, Create role, Add a location at the tabs' right end, no row of their own |
| P1332 | A role, then the Owner role | Modules in boxes by sidebar group; Find a module; A Held by tile with the count ("Nobody yet" when none) |
| P1333 | A group | Members and Roles tiles; Members and Roles cards side by side, each with its form inside |
| P1334 | Locations, then Invite people | Each location on its own coloured icon; Invite's addresses left, role right |

From [screens](../packages/screens/README.md) (2026-12-05, the owner's picks):

| # | Open | You should see |
|---|---|---|
| P1451 | Users, then System's Status | Signed in today, Access requests and Checkup as plain blue links with their icons, no chips |

From [record](../archive/records/2026-12-05-greyed-out-roles.md):

| # | Open | You should see |
|---|---|---|
| P1483 | New role, Viewer, with a Deny of your own | "Left out what you can’t give"; that box greyed, "Denied to you" |
| P1484 | Invite, a user's Permissions | Its role greyed, who to ask |
| P1485 | New key, every role carries it | "No role you can give a key" |

From [record](../archive/records/2026-12-06-users-access-rework.md):

| # | Open | You should see |
|---|---|---|
| P1553 | Users, search Front desk | Assigned to; Deactivated in amber |
| P1554 | Invite a good and a bad address | The bad one stays, with why |
| P1555 | A deactivated user | Amber band, Reactivate or "Ask your Owner" |
| P1557 | Access reviews, Start a review | An open location is not offered |
| P1559 | Vendor access, At any time | Warning colour; asks first |

From [record](../archive/records/2026-12-07-alerts-and-error-codes.md):

| # | Open | You should see |
|---|---|---|
| P1598 | Sign in, use it an hour | No "another browser" alert |
| P1599 | Alert with a KIT-E code, its link | What it means, what to do |
| P1600 | Audit log, open a Refused entry | Tinted note, code link, fact tiles |
| P1601 | A person, Permissions, pick 3, Save | Saved, no error |
| P1602 | A person, Permissions, CRM: page off | Amber band; row says Off |
| P1603 | That member opens /crm | "CRM is switched off for you" |

From [record](../archive/records/2026-12-08-json-view.md):

| # | Open | You should see |
|---|---|---|
| P1634 | Role JSON: `lists.raed`, Check | "Did you mean"; a lost comma: line, column |
| P1635 | Fix, Check, Save | Check lists changes only; Save applies |
| P1604 | A role you made; tap a module's name, then More | It opens; More sits on the title's line |

From [record](../archive/records/2026-12-09-deactivate-not-delete.md):

| # | Open | You should see |
|---|---|---|
| P1712 | The stuck role, Assigned to | No unnamed key; Deactivate |
| P1713 | Deactivate, confirm | Deactivated--Name, amber band |
| P1714 | Roles, Deactivated | Listed there |

From [record](../archive/records/2026-12-09-export-import-permissions.md):

| # | Open | You should see |
|---|---|---|
| P1702 | Role with Edit, no Import: Contacts | No Import, ticks or bulk bar |
| P1703 | People, role without download | No Download CSV |

From [record](../archive/records/2026-12-10-access-follow-ups.md):

| # | Open | You should see |
|---|---|---|
| P1772 | A group, remove a member | Head in the section colour; only Remove red |
| P1773 | Groups, one with no role | Amber row, No role yet, a chevron |

From [record](../archive/records/2026-12-10-own-allow-deny-on-areas.md):

| # | Open | You should see |
|---|---|---|
| P1774 | A user with their own Allow or Deny | No Direct Allow and Deny card; "3 Allowed", "1 Denied" under the areas |
| P1775 | A user's page, phone and laptop | Status, Role, Last sign-in, Member since in one plain strip, no coloured boxes |
| P1776 | Users, Pending invitations | Cancel invitation: quiet button; asks first |
| P1960 | Press a choice, then reload at once | Look holds; one request after 2 s, none per page |
| P1961 | Open Customers twice | Second opens as fast; the bell still moves on a new notice |
| P1962 | Sign out, sign in as another person | None of the first person's choices |
| P2000 | A user, Access | A card, then areas by group with levels |
| P2001 | Press an area | Its permissions; filters All, On, Off, Changed; All areas link |
| P2002 | Pick Allowed, press Save | Same area; toast with Undo; row ticks, says On, added |
| P2107 | Pick, Review changes | Before and after; nothing saved |
| P2108 | Save, Undo; pick, leave | Restored; leaving asks |
| P2201 | Access requests: Waiting, All; pick two, Approve | Both given; All lists them as Approved |
| P2202 | Pick one, set a date, Set end date | Role given until that day |
| P2203 | Person, Copy access, Preview, Copy | Added list first; then copied |
| P2204 | Person, Offboard, Offboard | Steps shown; account off |
| P2205 | Changes to their account, Undo a role | Role ends; new line in history |
