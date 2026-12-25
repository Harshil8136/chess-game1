# @oltrem/wiki

The company's own pages: how-tos, policies and notes, in a tree, each at a place whose roles decide
who reads and edits it. An add-on, off until it is ticked.

## Using it

`createWiki({ index, bindings })`. Two capabilities on plane 42, read at the page's place:
`wiki.read` (read, search, history) and `wiki.edit` (changes).

## A page

Limits are `LIMITS` in `src/wiki.ts`.

| Part | What it is |
|---|---|
| Title, text | `title` (200); `body` (50,000), written in Markdown drawn by `src/text.ts` |
| Place | A top page names it; a page inside another takes its parent's |
| Version | Each save adds one; a save over an older one is refused (409), its words kept |
| Owner, review | Every 30, 90, 180 or 365 days, or never; the owner's save is a review |
| Archived | Out of the wiki and the search until restored; not with live pages inside it |

The text is Markdown plus `[[Page title]]` links to another page. A link goes only to `http(s)`, `mailto` or a page of the portal.

## Pages and routes

`/wiki` shows the tree, or a table for **Due for review** or **Archived**. Empty: ready
pages by business kind or `.txt`/`.md` files (`/add`). A refused save keeps the words.

Its box answers a question with a passage, without AI (`answer.ts`, `find.ts`): one that holds 60% of
the asked words by their stems and the company's same words (`wiki.same_words`). Else a person is
asked (`/ask`, `asks.ts`), by a task or their Needs you, until a page is made with `answers`.

Beside the work (`wiki.beside`): a page tied to a page of work, or to records whose name says some
words, is a card there (`howTo`, `beside-view.tsx`), step by step (`steps.ts`), kept in the browser
(`/ui/howto.js`). "Not right" is a note to its owner.

`/wiki/steps` writes a how-to while its writer works (`/ui/do-once.js`): this tab, 30 minutes, only
the portal's own words (`portal-words.mjs`), nothing on `QUIET` pages.

A live fact (`{{price:<id>|Name}}`, also `stock`, `person`, `setting`) is read when the page is shown,
from the module that has it (`live` in its manifest) and by the reader's own rights (`live.ts`); it is
put in with @ (`/ui/know-write.js`). A typed price that is not on the price list is said to who edits
(`typed.ts`). Everybody must read a page (`reading.ts`): once or every year, with questions at its end
(`questions.ts`, `/wiki/:id/questions`); a wrong one shows
the part to read again and is counted.

Routes are under `/api/wiki` (`src/module.ts`, `src/true-routes.ts`): `wiki.read`, and for a
write `wiki.edit` at the page's place.

## Tables and errors

`0195`: `wiki_pages`, `wiki_versions` (each save); `0328`, `0333`: `wiki_asks` (questions, and notes
on a step); `0334`, `0361`: `wiki_reads`. No errors of its own.

Not built: pictures and files inside a page; a page open to people outside the company.
