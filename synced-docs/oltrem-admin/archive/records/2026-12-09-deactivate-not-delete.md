---
title: "Keys, roles and groups are deactivated, never deleted"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Keys, roles and groups are deactivated, never deleted

**Asked.** The owner, 9 Dec: a role's Remove could not be used, held by two "API key: unnamed"
holders. "Instead of deleting things like API key roles we always deactivate it and change name
... so it never overlaps, ONLY authorized users can see those ... investigate deeply".

**Why it broke.** Removing a key deleted its row but left its role grant in force, so the role
listed a nameless holder; and a role that was ever given could never be removed.

**Changed.**

- Removing an API key, a role or a group now deactivates it in one batch: every grant it carries
  ends, it is renamed `Deactivated--Name` (with six characters of its id if that name is taken),
  and the row stays, so the audit log and activity keep naming it. A key is also revoked.
- A deactivated role or group cannot be given, edited or joined ("This role is deactivated.");
  the access check ignores it even if a grant were left.
- Lists hide them; whoever manages that kind sees a "Deactivated (n)" link. Their page shows an
  amber band. The role and group pages offer Deactivate with a confirm, the Owner role excepted.
- Migration `0159_iam_deactivate.sql` (core-config) adds `deactivated_at` to roles and groups and
  ends the grants still held by keys already deleted or revoked, which clears the stuck role.
- Users were already deactivated, never deleted; locations stay refused while in use.
- The orb's canvas reads colours with `willReadFrequently` (a console warning).

**Checked.** `modules/iam/test/governance.test.ts` and `keys.test.ts` (role held by a person, a
group and a key; a role once given; members kept; key row kept; the migration ends an orphan
grant), the screens tests, `pnpm verify`. Phone tests P1695-P1697.
