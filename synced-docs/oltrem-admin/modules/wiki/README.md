# @oltrem/wiki

The company's own pages: how-tos, policies and notes, in a tree, each at a place whose roles decide
who reads and who edits it. An add-on, off until it is ticked.

## Using it

`createWiki({ index, bindings })`. Two capabilities on bit plane 42, read at the page's place:
`wiki.read` (read, search, history) and `wiki.edit` (every change).

## A page

Limits are `LIMITS` in `src/wiki.ts`.

| Part | What it is |
|---|---|
| Title, text | `title` (200); `body` (50,000), written in Markdown and drawn by `src/text.ts` |
| Place | A page on the top names its place; a page inside another takes its parent's place |
| Version | Each save adds one; a save over an older one is refused (409), keeping what was typed |
| Owner, review | Every 30, 90, 180 or 365 days, or never; the owner's own save counts as a review |
| Archived | Out of the wiki and the search until restored; a page with live pages inside it is not archived |

The text is Markdown plus `[[Page title]]` links to another page. Never drawn as HTML; a link goes only to `http(s)`, `mailto` or a page of the portal.

## Pages and routes

`/wiki` shows the tree, or a table for **Due for review** or **Archived**. Empty, it offers ready
pages by business kind or `.txt`/`.md` files (`/add`). A refused save keeps the words.

Its box answers a question with a passage, without AI (`answer.ts`, `find.ts`): one that holds 60% of
the asked words by their stems and the company's same words (`wiki.same_words`). No answer: a person
is asked (`/ask`, `asks.ts`), by a task or their Needs you, until a page is made with `answers`.

Beside the work (`wiki.beside`): a page tied to a page of work, or to records whose name says some
words, is a card there (`howTo`, `beside-view.tsx`), one step at a time (`steps.ts`). The step and
its clock stay in the browser (`/ui/howto.js`). "Not right" is a note to the page's owner.

`/wiki/steps` writes a how-to while its writer works (`/ui/do-once.js`): this tab, 30 minutes, only
the portal's own words (`portal-words.mjs`), nothing on `QUIET` pages.

A live fact (`{{price:<id>|Name}}`, also `stock`, `person`, `setting`) is read when the page is shown,
from the module that has it (`live` in its manifest) and by the reader's own rights (`live.ts`); it is
put in with @ (`/ui/know-write.js`). A price typed by hand that the price list does not know is said to
who edits (`typed.ts`). A page can be one everybody there must read, until each says so (`reading.ts`).

Routes are under `/api/wiki` (`src/module.ts`, `src/true-routes.ts`): `wiki.read`, and for a
write `wiki.edit` at the page's place.


## Tables and errors

`0195`: `wiki_pages`, `wiki_versions` (each save); `0328`, `0333`: `wiki_asks` (questions, and notes
on a step); `0334`: `wiki_reads`. No errors of its own.

Not built: pictures and files inside a page; a page open to people outside the company.
