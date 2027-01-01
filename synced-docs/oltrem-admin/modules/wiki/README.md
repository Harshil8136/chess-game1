# @oltrem/wiki

The company's how-tos, policies and notes, in a tree, each at a place whose roles decide who reads
and edits it. Off at first.

## Using it

`createWiki({ index, bindings })`. Two capabilities on plane 42, read at the page's place:
`wiki.read` (read, search, history) and `wiki.edit` (changes).

## A page

Limits are `LIMITS` in `src/wiki.ts`.

| Part | What it is |
|---|---|
| Title, text | `title` (200); `body` (50,000), Markdown read by `src/text.ts` |
| Place | A top page names it; a page inside another takes its parent's |
| Version | Each save adds one; a save over an older one is refused (409), its words kept |
| Owner, review | Every 30, 90, 180 or 365 days, or never; the owner's save is a review |
| Archived | Out of the wiki and the search until restored; not with live pages inside it |

`[[Page title]]` links to another page; a link goes only to `http(s)`, `mailto` or the portal.

## Pages and routes

`/wiki` and `/wiki/:id` are the shelf, wheel or lines (`/ui/wiki-{shelf,rings,lines}.js`), kept
in the browser: `GET /shelf` (`page-model.ts`, six reads, 500 pages) and, for one,
`GET /pages/:id/open`: its words as blocks, what is live in them never kept.
`/wiki/:id/settings`: owner, readers, place. `/wiki/start`: ready pages or `.txt`/`.md` files (`/add`).

A passage answers its box, no AI (`answer.ts`, `find.ts`): one that holds 60% of the asked
words by their stems and the same words (`wiki.same_words`). Else a person is asked (`asks.ts`), by a
task or their Needs you, until a page is made with `answers`.

Beside the work (`wiki.beside`): a page tied to a page of work, or to records by words in their name,
is a card there (`beside-view.tsx`), step by step (`/ui/howto.js`). "Not right" notes its owner.

`/wiki/steps` writes a how-to while its writer works (`/ui/do-once.js`): this tab, 30 minutes, only
the portal's own words (`portal-words.mjs`), nothing on `QUIET` pages.

A live fact (`{{price:<id>|Name}}`, also `stock`, `person`, `setting`) is read when the page is shown,
from the module that has it (`live` in its manifest) and by the reader's own rights (`live.ts`); it is
put in with @ (`/ui/know-write.js`). A typed price not on the price list is said to who edits
(`typed.ts`). A page everybody must read (`reading.ts`), once or every year, may end in questions
(`questions.ts`, `/wiki/:id/questions`).

Routes are under `/api/wiki` (`src/module.ts`, `src/true-routes.ts`): `wiki.read`, and for a
write `wiki.edit` at the page's place.

## Tables and errors

`0195`: `wiki_pages`, `wiki_versions` (each save); `0328`, `0333`: `wiki_asks` (questions, and notes
on a step); `0334`, `0361`: `wiki_reads`. No errors of its own.

Not built: pictures and files inside a page; a page open to people outside the company.
