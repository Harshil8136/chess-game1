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

Owed from before 2026-11-19: [the archived list](../archive/phone-tests/phone-tests-users.md).

## Owed

From [record](../archive/records/2026-12-01-someone-leaves.md):

| # | Open | You should see |
|---|---|---|
| P1143 | Another person's Sessions page | When they leave: each item "ends with the press" or "close by hand" |
| P1144 | They left, then End their access | Account off, sessions gone, their file links end; the rest stays listed |

From [record](../archive/records/2026-11-25-api-keys-management.md):

| # | Open | You should see |
|---|---|---|
| P660 | Run the How to use curl line | JSON back; Calls lists it a minute later |
| P662 | Rotate, keep the old secret 1 hour | The new key shown once; calls work with both until the hour is up |
| P663 | Change access to another role | Details shows it; History lists each step |
| P664 | Revoke, then Delete | Then only Delete; the key leaves the list, the Audit log keeps both |
| P665 | Open an old key account link from Users | Says it is an API key, links its page |

From [record](../archive/records/2026-11-25-api-key-pages-made-over.md):

| # | Open | You should see |
|---|---|---|
| P667 | API keys, How to use | Four chips; cURL, JavaScript, Python with Copy; an endpoint opens its cURL |
| P679 | Integrations, Developer: the chips; then API keys, How to use | The API keys chip opens the keys; API reference links to How to use and API keys |

From [record](../archive/records/2026-11-25-api-reference-and-openapi.md):

| # | Open | You should see |
|---|---|---|
| P794 | API keys, How to use: tap another part's chip, open a POST route | One part's routes at a time, with its Body fields and a cURL call |
| P795 | How to use, OpenAPI file; then a key's | The JSON file downloads |
| P796 | Home, as an Owner, a key ending within 7 days or unused 90 | Needs you names the key and opens it |

From [record](../archive/records/2026-11-25-sign-in-used-elsewhere.md):

| # | Open | You should see |
|---|---|---|
| P646 | Two browsers: Your sign-ins, Sign out the other | Asks first; that one is signed out |
| P647 | After P644: Your sign-ins; Owner: their Sessions | "Also used from …" in attention colour |
| P644 | Phone signed in; VPN to another country, open a page | Email "used from another country", both places, your time; Owner: in Alerts |
| P645 | Sign in from a new browser, open the email | Subject names browser and country; your local time, UTC beside |

From [record](../archive/records/2026-11-24-sign-in-alerts-on.md):

| # | Open | You should see |
|---|---|---|
| P643 | Settings, Modules, Access | Sign-in alerts on; a new browser brings the email |

From [record](../archive/records/2026-11-24-report-a-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P640 | My access, Your sign-ins | Report a sign-in and Sign out everywhere in one row; Report asks first |
| P641 | Two browsers: Report and sign out on one | Both signed out; a Critical email names you and the other browser |

From [record](../archive/records/2026-11-22-main-inbox-step.md):

| # | Open | You should see |
|---|---|---|
| P400 | Notifications, scroll past How you are told | Keep portal emails in your main inbox: Gmail filter, Add to contacts, Send me a test; four steps |
| P401 | Press Send me a test | A notice; within a minute, the email "Is this email in your main inbox?" |
| P402 | Computer: Gmail Settings, Filters and Blocked Addresses, Import filters, Create | One filter from the portal's domain: Primary, never Spam |
| P403 | On the phone: Add to contacts | The phone offers to save one contact, named after the portal's mail, with its email addresses |
| P404 | Sign in from a new browser (Sign-in alerts on), open the email | Starts with Hello; its last line points to the one-minute step; tapping the address opens Notifications there |
| P405 | Users and access: invite another of your addresses, open the email | It starts with Hello and ends with Once you are in, and the same line |

From [record](../archive/records/2026-11-20-security-and-access.md):

| # | Open | You should see |
|---|---|---|
| P299 | As someone whose role is for one location only: Settings or Integrations | Refused, saying it is needed for the whole company; as the Owner, the page works |
| P300 | An invitation link in two tabs: press Accept in both | One account, one role; the other tab says the invitation was used or withdrawn |
| P301 | Developer, make a webhook whose address has a path; then Activity log | The log names only the host of the address |

From [iam](../modules/iam/README.md):

| # | Open | You should see |
|---|---|---|
| P126 | As the Vendor, invite an Owner | Invited; no second person asked |

### Email settings, Compose and the role editor, 22 November

From [record](../archive/records/2026-11-22-email-settings-compose-role-editor.md):

| # | Open | You should see |
|---|---|---|
| P418 | The arrow beside Send; then More | Schedule send with a day and time; More opens Save draft and Save as template. Bold, italic and list buttons sit under the message |

From [record](../archive/records/2026-11-23-locked-layout-user-page-policy-editor.md):

| # | Open | You should see |
|---|---|---|
| P457 | The same user, Permissions, JSON | Their policy with Format, Copy, Download; each role's JSON link |
| P458 | JSON: delete a comma | "Not valid JSON at line N, column N"; a valid edit shows what Save adds and ends |
| P459 | Settings, Name and icon, type a name and a Line | The sidebar, phone bar and tab preview change as you type |

From [record](../archive/records/2026-11-24-access-pages-review.md):

| # | Open | You should see |
|---|---|---|
| P505 | Users, Roles, a role, Assigned to | Its name as title; Assigned to, then Rank with Move up, Move down |
| P506 | Users, Groups with no groups | One empty state, No groups yet, saying what a group is for |
| P507 | As the Vendor: an Owner, Permissions, phone | One line "N of M permissions ... all but the Vendor's"; no blue box |
| P508 | The same page, a module with the Owner's own | Only what can be saved: From roles and Deny; Save refuses nothing |
| P509 | As an Owner (not the Vendor): another Owner, Permissions | Rows offer From roles and Allow only; the line says only the Vendor or another Owner can deny one |

From [screens](../packages/screens/README.md):

| # | Open | You should see |
|---|---|---|
| P549 | Users and access, Settings (then System, Settings) | Options in a card, then settings in a card headed Settings (System: one card per part, Alerts, Status, Backups), Set up under them |
| P574 | System, Audit log: pick Refused, on a phone and on a computer | No Name these filters field above the list; Filters shows 1; open it: Save view among the filters, which asks the name in a dialog |

From [record](../archive/records/2026-11-24-one-line-toolbar-and-colour.md):

| # | Open | You should see |
|---|---|---|
| P562 | System, Audit log: Filters on a phone; then on a computer | Search and Filters one line; Filters: When, Who, Result (Refused amber, Failed red), Section; computer adds Export |

From [record](../archive/records/2026-11-25-one-title-no-wrap-lighter-dark.md):

| # | Open | You should see |
|---|---|---|
| P654 | Files, then Starred, Recent and Shared with me | "Files" at the same size and place on each; no title on a line of its own; the chip shows which is open |
| P655 | Dark theme: Files, then Users and access, then a user | Lighter, blue-tinted greys, not near-black; each section's tile beside its name on a phone; no button or chip words on two lines |

From the 2026-11-25 row in the [verification log](../archive/records/2026-11-25-to-26-verification-log.md):

| # | Open | You should see |
|---|---|---|
| P656 | Files, + New; a row's ⋯ menu; New folder, light and dark | Each menu opens at its button, a lightly coloured card with coloured icons; the New folder dialog is tinted, the page behind only dimmed |
| P657 | Files, + New on a phone and a computer; a file row's ⋯ menu near the foot of the list | Every item shows in full; the menu stays on screen and moves with the page when you scroll |
| P666 | Settings, pick another colour, Save changes; any form's main button on a slow connection | The orb shows over the button's words; the button keeps its size and nothing moves |
| P685 | The search box: type token, history, then a setting's or person's name | API keys, then Audit log, under Pages; settings, people and other finds listed under them; a tap opens one |
| P673 | System, Alerts; Users and access, Settings | Each card has a coloured top edge, its table head a matching tint; the counts carry the colour |
| P975 | Tap the search box, type new, pick Create API key | Before typing, Actions lists Write an email, Invite a user, New role and more; typing new lists them by name; Create API key opens its form at once |
| P690 | As an Owner: Users | Signed in today chip opens that list; Not used lately only after 45 days unused |
| P691 | Signed in today, then New browser or country, then Unusual | Each chip narrows the list and keeps its count; an empty one says None in the last 24 hours |
| P692 | Users, search a user's full email address | Their page opens straight away; part of an address still lists the matches |
| P693 | As a member, ask for a role on My access; then as the Owner open Users | "1 access request waits for you" at the top, Review opens Access requests |
| P694 | As an Owner: Users, Signed in today, History | Every sign-in, newest first; Signed in and Refused narrow it; Older shows the next fifty, Newest comes back |
| P695 | Sign-in history, then Users: Download CSV | Each saves a CSV; the Audit log names each download |
| P696 | As a member with no access to manage people: Users | No Download CSV button |
| P770 | As an Owner, a user with a role; Roles, Change | Each role card says what it gains in green and loses in red; the one held says Their role now |
| P771 | On the same user, Add role | Each card says what it would add; none says Loses |
| P772 | On a user, Roles, Copy access | Each other user with a role you may give that this one lacks, saying exactly what Copy adds |
| P773 | Press Copy on one of them | "The access was copied": new roles listed, old ones kept |

From [record](../archive/records/2026-11-25-dialogs-remade.md):

| # | Open | You should see |
|---|---|---|
| P750 | Customers, Add a customer; computer, phone | Rose icon tile head; email and name side by side, stacked on a phone; fixed foot |
| P751 | Expenses, Claim an expense, scroll the form on a phone | Only the fields scroll; the head and the Claim it foot stay |
| P753 | A user's page, Block sign-in; then any list's bulk Remove | The icon tile and the main button red |
| P754 | Any dialog: press the close button, then open it again and tap outside it | It closes both ways; the page stays where it was |

From the dialogs skill:

| # | Open | You should see |
|---|---|---|
| P790 | Customers, Add a customer: type a name, tap outside the dialog | It stays open; its foot asks "Discard what you typed?" with Keep editing and Discard |
| P791 | In that question press Keep editing; tap outside again, press Discard | Keep editing returns to the field; Discard closes the dialog, and reopening it shows it empty |
| P792 | Open the same dialog, type nothing, tap outside; then type and press Cancel | Both close at once: only a tap outside or Escape after typing asks |
| P793 | Tasks, New task: type a few words in Notes | A count like "12 / 4000" follows each letter; with a keyboard, Ctrl+Enter saves like the main button |

From [record](../archive/records/2026-11-20-codebase-review.md):

| # | Open | You should see |
|---|---|---|
| P653 | Sign in as someone who may give access but lacks a permission a lower role carries; Users, Invite | That lower role is not offered; roles whose every permission they hold are |

From [record](../archive/records/2026-11-25-solid-sidebar-and-page-menus.md):

| # | Open | You should see |
|---|---|---|
| P674 | Any page, light and dark; then close the sidebar | Sidebar one solid colour, icons bare in their group colour; the page tinted with a bar at its edge |
| P675 | Email, then Drafts, then More | Nothing under Email in the sidebar; under the title Compose, folders as chips with counts; More opens Settings |
| P676 | Integrations | Apps, Email services, API keys and Developer as tabs; API keys opens the keys |
| P677 | Home, System and a list with coloured sections, light and dark | The group colours bright and even, easy to tell apart on both themes |
| P760 | On a phone, Email, Compose, then open an email | The folder row shows on the lists; Compose and an open email fill the screen under their own head, the formatting bar above Send in full |

From the 2026-11-26 row in the [verification log](../archive/records/2026-11-25-to-26-verification-log.md):

| # | Open | You should see |
|---|---|---|
| P990 | Users and access, Users, on a computer then a phone | Each user one row: name, roles, last sign-in, any state but Active; on a phone the roles under the name |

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

### API keys remade, 2 December

From [record](../archive/records/2026-12-02-api-keys-remade.md):

| # | Open | You should see |
|---|---|---|
| P1178 | API keys, only the Owner role | "Make a role for keys first"; Make a Viewer role |
| P1179 | API keys, computer then phone | Buttons in one row; At a glance beside, then under |
| P1182 | Make one: a section at Edit, 50 a day | Shown once; five tabs |
| P1184 | Permissions: change a level | Save and Discard appear; saved level on Overview |
| P1185 | Pause, call with it, Resume | Amber dot; refused; works again |
| P1186 | Pause all, Resume all | All Paused, then Works; in History |

### API keys for AI apps, 2 December

From [record](../archive/records/2026-12-02-api-keys-for-ai-apps.md):

| # | Open | You should see |
|---|---|---|
| P1231 | Make a key for Cursor | Add to Cursor; its logo |
| P1233 | Its History | From AI apps, Refused, Changes |
| P1234 | Claude: add a note (Edit) | Added; History says Claude |
| P1235 | A key's Overview | A row a level; Connected app |
| P1236 | Set all shown to Manage; find tas, None | All Manage, Tasks None |
| P1237 | Make a key for Claude, no name | Named Claude |

### Users and access, the whole section, 3 December

From [record](../archive/records/2026-12-03-framed-desktop.md):

| # | Open | You should see |
|---|---|---|
| P1331 | Users, Roles, Locations on a computer | Invite, Create role, Add a location at the tabs' right end, no row of their own |
| P1332 | A role, then the Owner role | Modules in boxes by sidebar group; Find a module |
| P1333 | A group | Members and Roles tiles; Members and Roles cards side by side, each with its form inside |
| P1334 | Locations, then Invite people | Each location on its own coloured icon; Invite's addresses left, role right |

From [screens](../packages/screens/README.md) (2026-12-05, the owner's picks):

| # | Open | You should see |
|---|---|---|
| P1450 | A role, then the Owner role | A Held by tile with the count ("Nobody yet" when none) |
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
| P1776 | Users, Pending invitations | Cancel invitation is a quiet button; it asks first |
