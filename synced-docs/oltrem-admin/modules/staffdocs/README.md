# @oltrem/staffdocs

Staff documents: a licence, certificate, training record, ID or contract of one person at a
location, with its picture, the day it runs out and a reminder before. Four tables in the client's one
database, pictures in its one bucket, no document deleted (it is archived).

- A document has a person, a location, a kind and a title; a number, issue and expiry days, a note, a
  reminder (0 to 90 days before; 30 at first) and a picture (photo or PDF, 10 MB) are optional.
- **Who sees what.** A person always sees their own. `staffdocs.read` shows everyone's at a
  location; `staffdocs.manage` (bit plane 44) also changes them there. A ready-made Viewer or Member
  holds neither.
- **What everybody needs** is one list for the company: the grid's columns. A document fills the
  need of its title, else the only need of its kind (`needFor`). Until a list is chosen the columns
  are the kinds somebody has. A need can be left out for one person (`staffdocs_cells`).
- **Reminders.** From its reminder day a document waits in Needs you, for its person and whoever
  manages its location.
- **Asking for a photo.** One link a person and a need, by email or to copy, opens a page without a
  sign-in for 14 days (only its hash is kept). The photo waits in Needs you for a yes (to the photo looked at, by `photoId`) from who
  manages the place that asked (no other place takes it over meanwhile), then is the document, or the next one. Emails go five people a press.
- **A new one** archives and links the old one (`replaced_by`) in one batch.

## Routes (under `/api/staffdocs`)

For "any account" the store narrows the answer to what the person may see.

| Route | Needs |
|---|---|
| `GET /docs` (`view` all, due, archived; `q`; `personId`), `GET /board` (`q`, `page`) | any account |
| `POST /docs` | `staffdocs.manage` at the location |
| `GET /docs/:id`, `GET /docs/:id/photo` | the person, or either right at its location |
| `PATCH /docs/:id`, `PUT /docs/:id/photo`, `POST /docs/:id/renew`, `/archive` | `staffdocs.manage` there |
| `GET /needs`, `POST /needs/skip`, `/asks`, `/asks/all` | `staffdocs.manage` |
| `POST /asks/mine` | any account, their own |
| `GET`, `POST /asks/:personId/:needId`, `GET …/photo` | `staffdocs.manage` at its location |
| `GET`, `POST /hooks/staffdocs/:token` | the link |
| `PUT /needs`, `PUT /steps` | `staffdocs.manage` at the company |
| `GET /search`, `/todo`, `/steps`, `/onboarding` (`personId`: their steps too) | any account |
| `POST /onboarding`, `/onboarding/stop` | `staffdocs.manage` at the location |
| `POST /onboarding/:id/done` | the person, who does the step, or `staffdocs.manage` there |

AI apps have `find_staff_documents`; their changes ask first. A privacy request finds a person's
documents and asks. Every change is an audit row.

## Starting

One company list of up to 30 steps: before the first day, on it or in the first month, each with who
does it, ticked by hand or by a current document of its kind there. People already starting keep
theirs. A step waits in Needs you for who does it, the later ones once the first day has come. A
location's people start at one location at a time (`KIT-E-4901`).

## Pages

`/staffdocs` (what comes next and the grid; at first, what everybody needs), `/staffdocs/starting`,
`/staffdocs/settings`, `/list`, `/check`, `/:id`. Sheets: `/ui/sd.css`, `/ui/sg.css`.
