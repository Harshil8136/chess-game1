---
title: "Sections switched off for a role, a group or a person"
status: record
owner: vendor
last_verified: 2026-12-07
sources: [this commit]
---

# Sections switched off for a role, a group or a person

**Changed.** Whoever holds the new permission "Turn sections off for roles, groups and people"
(`iam.sections.manage`) can switch any section (CRM, Email, ...) off on a role's, a group's or a
person's page. **Why.** The owner (7 Dec): "turn off Page access to individual user or role. some
group of user have nothing to do with CRM if they only handle send email". His picks: its own
permission, seeded onto everyone who may give access now; set on roles, groups and people; Off
wins over any role.

| Part | Before | Now |
|---|---|---|
| Sidebar, search, pins | every module with pages | only modules the person holds something in and that are not off |
| A closed section's pages | the module's own 403 per call | the page says "CRM is switched off for you" or "no access", Contact your administrator |
| The check | allow and deny bits | `off` in the compiled access first: `section_off`, an Owner's shortcut and `.self` routes too |
| Storage | none | `iam_section_offs` (migration 0149), read in the compile's one batch |

```mermaid
flowchart LR
  A[Role, group or person page: Sections] -->|PUT /sections, whole list| B[(iam_section_offs)]
  B --> C[compile: off per person]
  C --> D[can: section_off]
  C --> E[/me hidden/]
  E --> F[sidebar, search, page notice]
```

**Floors.** Never your own sections, a group you are in or a role you hold; never the Owner role;
an Owner always keeps Users and access; a role only below your rank. A change to a role or group
bumps the company's policy version, so every session recompiles; a person's record is rewritten.

**Lightweight.** One more statement in the compile batch (only on a recompile), none per page:
`/me` carries `hidden`, cached per access hash.

**Checked.** `modules/iam/test/sections.test.ts` (group, role, person, floors, Owner),
`packages/screens/test/sections.test.ts`, `module-pages.test.ts` (closed page), locally at 390 and
1440 px. Phone tests P1602-P1603.

**Left.** A roles x sections grid on the Roles list; sections switched off for the whole portal
still appear in the list.
