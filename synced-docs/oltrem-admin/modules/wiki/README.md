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

`/wiki` shows the tree, or a table for a search, **Due for review** or **Archived**. Empty, it offers
ready pages by business kind or `.txt`/`.md` files (`/add`), and a reader a way to ask for a page,
made a task (`/ask`). A page opens to its text, versions and review; a refused save keeps the words.

Routes are under `/api/wiki` (`src/module.ts` says what each does and needs): reading needs
`wiki.read`, every write `wiki.edit` at the page's place, a move at both. A list reads `scanned`
(1,000) newest first, or `found` (100) for a search. A page goes inside one at the same place, never
inside itself.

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
