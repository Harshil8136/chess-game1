---
title: "No row of its own for one small button"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/core-ui/src/theme.css, packages/core-ui/src/primitives/chip-row.tsx, modules/jobs/src/pages.tsx, packages/screens/src/users.tsx]
---

# No row of its own for one small button

**Changed.** The owner (2026-12-04): "many buttons and section bars have huge spacing used for a
single small context button ... for desktop its a huge problem". Then, on his phone, an API key's
Pause, Rotate, Change role and Revoke ran past the screen's edge and the page slid sideways.

**Measured.** A crawl of 113 pages at 1440 px listed every block at least 480 px wide that held
only one or two buttons and no words: 55, in five kinds.

| Kind | Where | Now |
|---|---|---|
| A record's commands under its card | tasks, time off, equipment, announcements, rooms, expenses, approvals, customers | on the title's line, before the main action |
| A card's own buttons under its text | a scheduled job (Run now, Pause), My access (Report a sign-in, Sign out everywhere) | the job's on the title's line; My access's beside the Sign-ins heading |
| A form's button stretched across the card | Add the comment, Clock in | keeps to its words on a computer (64 rem and up); a phone keeps the full width |
| The head's buttons wider than a phone | an API key, a task | the head's buttons wrap inside the screen |
| A form's own Save at its foot | Create list, Connect Brevo, Send invitations | kept: where the eye ends a form (GitHub's Primer: bottom left by default) |

```mermaid
flowchart LR
  A[Title and main action] --> B[Record card] --> C[Row: Change it, Remove it] --> D[Comments]
  E[Title, Change it, Remove it, main action] --> F[Record card] --> G[Comments]
```

Before (top), a record's commands took a row under its card; now (bottom) they share the title's
line, so the content starts one row higher.

`CommandRow` with nothing to show renders nothing, so a read-only person gets no empty row.

**Left as it is.** A lone filter row with no search beside it (Email's Active and Archived, Time
clock's Mine and Team, Privacy's Open and Closed); the 2-column facts card leaving half a row
empty when it holds an odd number. Both are next.

**Checked.** `pnpm verify` (summary in the commit); the crawl again: none of the four changed
kinds left; an API key at 390 px: 477 px wide before, 380 after. New tests: the head's wrap rule,
an empty `CommandRow`, a task's and a job's commands in the head. Not checked: a live portal
(P1353–P1356).
