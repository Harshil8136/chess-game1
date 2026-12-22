# @oltrem/wiki

The company's own pages: how-tos, policies, checklists and notes, written once and found by
everyone ("Opening the shop", "What to do when the alarm goes off"). Pages sit in a tree, each at a
place whose roles decide who reads and who edits it. Every save is kept as a version, so nothing
written is lost. A page can have an owner who reviews it every month, quarter, half-year or year;
when its day passes it waits in the owner's Needs you until they say it is still right or change it.
An optional add-on, off on a new portal until the Vendor ticks it on the Parts page.

## Using it

```ts
const wiki = createWiki<Env>({ index: iam.index, bindings: (env) => ({ db: env.DB }) });
const modules = [iam.module, /* ... */ withPages(wiki.module, wikiPages)];
```

It returns `store` and the manifest and stands on IAM and the audit log. No binding, secret,
variable or job. Two capabilities on bit plane 42, read at the page's place: `wiki.read` (read,
search, history) and `wiki.edit` (write, move, archive, review, bring a version back).

## A page

Limits are `LIMITS` in `src/wiki.ts`.

| Part | What it is |
|---|---|
| Title, text | `title` (200); `body` (50,000), written in Markdown and drawn by `src/text.ts` |
| Place | A page on the top names its place; a page inside another takes its parent's place |
| Version | Each save adds one; a save over an older version than the newest is refused (409), keeping what was typed |
| Owner, review | Every 30, 90, 180 or 365 days, or never; due when the day passes; the owner's own save counts as a review |
| Archived | Out of the wiki and the search until restored; a page with live pages inside it is not archived |

The text is read as headings (`#` to `###`), paragraphs, lists, checklists (`- [ ]`), quotes,
code blocks, rules, bold, italic, code, links and `[[Page title]]` links to another page. Nothing is
ever drawn as HTML: the reader turns it into blocks, and a link goes only to `http(s)`, `mailto` or
a page of the portal.

## Pages and routes

| Path | Shows |
|---|---|
| `/wiki` | Chips All pages, Due for review, Archived; **New page** in a dialog (place; start from Blank, How-to, Policy, Checklist or Meeting notes); a search of titles and text; the pages as a tree, or a table for a search or a view |
| `/wiki/:id` | Its path; the text; Read by, Owner, Review, Changed; the pages inside; **Edit**, **Still right** when due; New page inside; under More, Versions, Move, Review schedule, Archive (confirmed); an archived page's warning band with Restore it |
| `/wiki/:id/edit` | Title and text, with the version read; a refused save keeps the words |
| `/wiki/:id/history` | The versions, newest first; one read in full, and **Bring this version back** |

| Route | Needs | What it does |
|---|---|---|
| `GET /pages` (`view` all, review or archived; `q`) | `wiki.read` | `scanned` (1,000) newest first at the places the person may read, or `found` (100) for a search; the due count, and `more` |
| `POST /pages` | `wiki.edit` at the place | Writes one, as version 1 |
| `GET /pages/:id` | `wiki.read` at its place | One, with path (`depth` 20), children and its `[[links]]` |
| `PATCH /pages/:id` | `wiki.edit` at its place | Saves over the version read |
| `POST /pages/:id/move` | `wiki.edit` at both | Inside a page at the same place, never its own; or the top |
| `POST /pages/:id/schedule` | `wiki.edit` at its place | Review days; `own` makes the person the owner |
| `POST /pages/:id/reviewed` | `wiki.edit` at its place | Still right: the next day counts from now |
| `POST /pages/:id/archive` | `wiki.edit` at its place | `archived` true or false |
| `GET /pages/:id/versions`, `/versions/:version` | `wiki.read` at its place | The history (`versions` 100), one version |
| `POST /pages/:id/versions/:version/restore` | `wiki.edit` at its place | That version back as the newest |

Module parts: Needs you (the person's own pages past their day; one press says it is still right)
and search (titles and text where readable). Audited, refusals too: `wiki.create`, `.save`,
`.move`, `.schedule`, `.review`, `.archive`, `.unarchive`, `.restore`.

## Tables and errors

Migration `0195`: `wiki_pages` (place, parent, title, text, owner, review days, last review,
version, made, changed, archived) and `wiki_versions` (each saved title and text, by whom, when).
No errors of its own: bad input is `KIT-E-0422`, a stale save `KIT-E-0409`, no capability
`KIT-E-0403`, not there `KIT-E-0404`.

Not built: pictures and files inside a page (a link to Files does it); a page open to people
outside the company; a page read by the AI assistant as knowledge.

## Tests

`test/wiki.test.ts`: the text reader (blocks, inline parts, unsafe links kept as text); the
manifest; who may write where, refusals audited; versions, a stale save refused, a version brought
back; moves that keep the tree sound; review days, Needs you and Still right; archive and restore;
search where readable.
