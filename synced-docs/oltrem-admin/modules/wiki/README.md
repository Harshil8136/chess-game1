# @oltrem/wiki

The company's own pages: how-tos, policies and notes, in a tree, each at a place whose roles decide
who reads and who edits it. Every save is kept as a version. A page can have an owner who reviews it
on a schedule: past its day it waits in their Needs you. An add-on, off until it is ticked.

## Using it

`createWiki({ index, bindings })` takes the capability index and the database.
No binding, secret, variable or job. Two capabilities on bit plane 42, read at the page's place: `wiki.read` (read,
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
code blocks, rules, bold, italic, code, links and `[[Page title]]` links to another page. Never
drawn as HTML; a link goes only to `http(s)`, `mailto` or a page of the portal.

## Pages and routes

`/wiki` shows the tree, or a table for **Due for review** or **Archived**. Empty, it offers ready
pages by business kind or `.txt`/`.md` files (`/add`). A refused save keeps the words.

Its box answers a question with a passage, without AI (`answer.ts`, `find.ts`): a paragraph or list
item that holds 60% of the asked words, compared by their stems and by the company's own same words
(the setting `wiki.same_words`); nothing is kept for it. No answer: one of the people who may know
is asked (`/ask`, `asks.ts`); it is a task where Tasks is on, else in their Needs you, until a page
is made with `answers`, and the asker is told. `/ui/know.js` answers while typing.

Routes are under `/api/wiki` (`src/module.ts` says what each does and needs): reading needs
`wiki.read`, every write `wiki.edit` at the page's place, a move at both. A page goes inside one at the same place, never
inside itself.

Module parts: Needs you (the person's own pages past their day; one press says it is still right)
and search (the same passages). Audited, refusals too.

## Tables and errors

Migration `0195`: `wiki_pages` (place, parent, title, text, owner, review days, last review,
version, made, changed, archived) and `wiki_versions` (each saved title and text, by whom, when);
`0328`: `wiki_asks` (question, who asks, who is asked, its task, its page).
No errors of its own: bad input is `KIT-E-0422`, a stale save `KIT-E-0409`, no capability
`KIT-E-0403`, not there `KIT-E-0404`.

Not built: pictures and files inside a page; a page open to people outside the company.
