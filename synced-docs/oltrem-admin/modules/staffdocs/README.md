# @oltrem/staffdocs

Staff documents: a licence, certificate, training record, ID or contract that belongs to one person
at a location, with the day it expires and a reminder before it does. Free plan, three tables in the
client's one database, nothing deleted (a document is archived).

## What it does

- A document has a person, a location, a kind (licence, certificate, training, id, contract,
  other), a title, an optional number, an issue day, an optional expiry day, a reminder window
  (0, 14, 30, 60 or 90 days before; 30 by default) and a note.
- **Who sees what.** A person always sees their own documents. `staffdocs.read` shows everyone's at
  a location; `staffdocs.manage` (bit plane 44) adds, changes, renews and archives them there and
  also shows them.
- **Reminders.** A document inside its reminder window, or past its day, waits in Needs you for the
  people who manage its location and for the person it belongs to, with a link to it. A window of
  0 reminds on the expiry day itself and after.
- **Renew** records a new document that replaces the old one: the old one is archived and linked
  (`replaced_by`) in one batch, so the history is kept and a renewed document cannot be restored.
- Days are plain `YYYY-MM-DD`, counted in UTC.
- A cut list says so under the table (`more`).

## Routes (under `/api/staffdocs`)

| Route | Needs |
|---|---|
| `GET /docs` (`view` all, due, archived; `q`; `personId`) | any account; the store narrows it |
| `POST /docs` | `staffdocs.manage` at the location |
| `GET /docs/:id` | the person, or `staffdocs.read` or `manage` at its location |
| `PATCH /docs/:id`, `POST /docs/:id/renew`, `POST /docs/:id/archive` | `staffdocs.manage` |
| `GET /search`, `GET /todo` | any account; the store narrows them |

The AI door's action is `find_staff_documents`; its changes ask first. A privacy request finds the
person's documents (`personal`). Every change is an audit row:
`staffdocs.create`, `.edit`, `.renew`, `.archive`, `.unarchive`.

## Onboarding

The company has one checklist for new staff, up to 30 steps, each with an optional document kind.
Starting a person at a location copies the steps they do not have yet, so starting twice adds only
new ones. A step is done when ticked (by the person, or `staffdocs.manage` at the location), or
while the person has a document of its kind that is not archived or expired (read, never written).
A step taken off the checklist is archived; a step with the same title keeps its id. Open steps
wait in Needs you: the person's own, and how many people at your locations are still onboarding.

| Route | Needs |
|---|---|
| `GET /steps`, `GET /onboarding` | any account; the store narrows them |
| `PUT /steps` | `staffdocs.manage` at the company |
| `POST /onboarding` (`scopeId`, `personId`) | `staffdocs.manage` at the location |
| `POST /onboarding/:id/done` (`done`) | the person, or `staffdocs.manage` at the location |

Audit rows: `staffdocs.steps`, `.onboard`, `.tick`. The page is the Onboarding tab,
`/staffdocs?tab=onboarding`.

## Pages

`/staffdocs` (a line of numbers, All, Due soon and Archived, search, New document, a table of
person, document, kind, expiry and state) and `/staffdocs/:id` (facts, Renew, Edit, Archive, the
chain of renewals).

## Mounting

```ts
const staffdocs = createStaffDocs<Env>({ bindings: (e) => ({ db: e.DB }) });
// modules: [iam.module, staffdocs.module]; pages: import { pages } from '@oltrem/staffdocs/pages'
```

The migrations are `0197_staffdocs.sql` and `0202_staffdocs_onboarding.sql` (additive, idempotent). `person_id` is the
person's account id (`iam_principals.id`).
