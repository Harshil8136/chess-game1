---
title: "Users and access, reworked page by page"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [this commit]
---

# Users and access, reworked page by page

**Why.** The owner (6 Dec): find more faults like the phone find box, take better approaches and
rework Users and access in many parts. Every page was opened as Owner and Vendor at 390 and
1440 px, light and dark; the faults went to four builders, one per page group, then six reviewers.
The API key pages stay with the visual QA thread.

**Users list.** A search also finds the people holding a role by its name. A refused address goes
back into the invite box with the reason; the lowest role you may give is picked first; invites
answer with a plain notice. Deactivated reads in the attention colour; pending invitations show
only under Everyone and follow the search; empty chips hide.

**A user's page.** A refused press comes back to the page once with its reason. The head holds See
as them and a More menu (Sign out everywhere, Block, Deactivate, Copy ID). A deactivated or blocked
user shows the warning band with Reactivate or Unblock, or who to ask. Groups are named; Account
comes before Look; Owner is never picked first; an address breaks after its @ only.

**Roles.** One tally everywhere ("31 modules: 11 View, 20 Edit."); Start from comes first and asks
before replacing; a module shows only the levels it has; groups fold on a phone; More holds Copy,
Move up or down and Remove; "Reaches N people".

**Groups, locations, reviews, Vendor.** One open review a location (`KIT-E-2019`); Keep everything
left (`POST /api/iam/reviews/:id/keep-rest`); dates as "2 hours ago" and "In 14 days"; group rows
name their roles; locations as a tree with Rename; the Vendor door warns before it widens.

**Look.** Area names wrap; the find box takes its own line in a narrow role toolbar and on Time
off; crumbs are 44 px to a finger; record names clamp to two lines; avatar text is darker; file
inputs look like a quiet button; a destructive confirm opens from an outlined red button.

**Reviews.** Six reviewers (security, free plan, phone, accessibility, words, code). Fixed: Keep
everything left writes once per 90 grants (a loop ran past the 50 queries a request at about 20)
and records how many; Enter on a new role saves it; a refusal shows only on its own page; the
role search skips roles not started or only eligible; focus goes back to the menu after its
dialog; the picked level is ink, not the group's colour; group heads pass contrast; plainer words.

**Checked.** `pnpm verify` (see the commit). Every page above at 390 px (iPhone emulation) and
1440 px. Phone tests P1553-P1559. Not checked: a real phone.
