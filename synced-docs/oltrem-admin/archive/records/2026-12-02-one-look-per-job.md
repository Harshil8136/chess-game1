---
title: "One look per job, starting with a person's page (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [.claude/skills/ui-design-system/; .claude/skills/design-a-screen/SKILL.md; scripts/lib/looks.mjs; packages/screens/src/users.tsx; packages/screens/src/person-perms.tsx; packages/screens/src/people.tsx; packages/core-ui/src/theme.css]
---

# One look per job, starting with a person's page

**Changed.** The design rules now give each job on a screen one look (a table in the skill
`ui-design-system`), a page grammar where no level shows twice, the owner's visual rules in one
file (`owner-rules.md`) and the steps in a new skill, `design-a-screen`. `scripts/looks.test.mjs`
fails when a retired look comes back, and the screens test fails a page with two rows of tabs of
one level. A person's four views are the first built to it. **Why.** The owner, 2 Dec: a person's
Permissions page used "multiple sections using different visual look... terrible and confusing,
difficult to use, especially on PC", and the rules themselves prescribed that mix.

**Before → after.**

| | Before | After |
|---|---|---|
| Under the name | capsules for state, role, sign-in, since; a boxed row of pages | one line of words parted by dots, the role a link; underlined record tabs |
| Permissions or JSON | a second boxed switch beside the pages | List or JSON at the top right of the card |
| The areas | tiles with letter squares, a bar and a coloured level pill; a ring | one even list: the section's icon, name, level as a dot and a word, "2 of 9" |
| On a computer | an open area in two columns, Allow and Deny far from their words | the work in two thirds, What they have in a side column, controls beside the words |
| Save | a bar always on at the window's foot | shown in the card only after a change; the Deny tick only for a new Deny |
| Words | Inherit | From roles |

The plan (the grammar, the table and six batches, this one first) is the owner's Claude Doc "One
look per job: the Oltrem design plan". Next: a role's and an API key's pages; crowded toolbars;
states and counts; cards and meters; the rest.

**Checked.** `pnpm verify` (summary in the commit); the page seen at 390 and 1440 px, light and
dark, on the local portal (no sideways scroll); phone tests P1172-P1177. Not checked: a
production portal.
