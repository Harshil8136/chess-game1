---
title: "What you can't give is greyed out, with why"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [modules/iam/src/governance.ts, modules/iam/src/module.ts, packages/screens/src/forms.tsx, packages/screens/src/access.tsx, packages/screens/src/people.tsx, packages/core-ui/src/primitives/chip-row.tsx]
---

# What you can't give is greyed out, with why

**Changed.** The owner, 2026-12-05: saving a new role as an Owner was refused "you do not hold
“View the backups and the Time Travel bookmark” yourself", and the AI app page said "Make a role
for AI apps first" though roles existed. The cause was a Deny on that Owner's own account, set
from a Vendor sign-in: a Deny wins even for an Owner, and the check refused as built. Now every
page where a role is made or given knows beforehand what the person may give, and shows the rest
greyed out with the reason, so a save is never refused for it.

| Page | What it shows |
|---|---|
| A role's page, a new role | the permission's box off and muted with "Denied to you" or "You don't hold this"; a level the module can't reach is off; a ready-made role leaves it out and says so |
| Invite, a user's Add role, a group, a key, an AI app's sign-in | a role carrying such a permission greyed out, naming the permission and who to ask |
| A user's Permissions | no Allow or Deny on that permission, and why |
| Keys, AI apps, invite with no role left | "No role you can give …" and Make a Viewer role |

An Owner is told to ask the Vendor to remove the deny; anyone else, an Owner or the Vendor.

**How.** `GET /capabilities` carries `mine` per permission (held wherever the role is given with
`roleId`, at `scopeId`, or anywhere) and `denied` when a deny of the person's own is why;
`GET /roles` carries `mine` and `lacking`. A role's save checks a new permission at every place
the role is given (`roleGivenAt`, `holdsWhere`), as the page does. The server's refusals are
unchanged; importing a role refuses in the same words before it sends. `ChoiceChip.disabled`
greys a chip and its radio.

**Cost.** One more statement on a role's page (where it is given), none elsewhere. No table,
column, setting or KV.

**Checked.** The IAM route test (`mine`, `lacking`, `denied`), the chip test, the client
template's screens test (Viewer, invite, a user's page, a refused save), screenshots at 390 and
1440 px. P1483-P1485.

**Left.** The Deny on the live Owner account stays until the Vendor removes it (the user's
Permissions, Deny back to From roles) or the owner says to.
