# @oltrem/ai

The portal's own AI: Workers AI, or a provider whose key the company added, inside spending limits. Tables in `AI_DB`. Add-on `ai`, on from the start.

## Pages (one set of tabs, its own Settings last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | `ai.assistant.run`; `/ai/style`: your own words |
| Activity | `/ai/activity` | your questions (everyone’s: `ai.logs.read`), charts, Find; `?view=changes`: what AI changed, with Undo; `?view=can`: what AI can do for you (`can.ts`) |
| Models | `/ai/models` | `ai.usage.read`: the model of each job, a price line a provider; `ai.settings.manage` changes a job, `ai.budget.manage` a key's limit |
| Keys | `/ai/keys` | `providers.manage`: Integrations' key forms |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: the library, Try it |
| Settings | `/ai/settings` | `ai.settings.manage`: how AI acts, what each role gets by section (`reachOf`), spending (`ai.budget.manage`), features, privacy, instructions with a Test |

## Routes under `/api/ai`

Write a route with `routesOf(kit)` (`kit.ts`), a query with `` sql(db)`…` `` and several at once with `trip` (`sql.ts`), a panel button with `ai-kit.js`.
Beside each route's `summary`: `POST /ask` answers `call`, `conv`, `cost`, `model` and `sources`, the header `x-ai-used` (0 to 100), and NDJSON with `accept: application/x-ndjson`; `POST /file` gives a file's words for `files` of `/ask`; `GET /convs/:id` each answer, or why there is none, and its `acts` (a waiting one never to an API key); `POST /picture` a picture as a form's values (not kept, unsure empty); `GET /reach?parts` sorts what AI may do by part.

## Asking

`scrub.ts` takes a typed key out first. The base prompt and the company, feature and person layers (the company's wins),
then five knowledge passages, or a small library whole. The page title and a file's words (`file.ts`; a picture's by a model that sees; never kept, every change waits from then on)
go in the next message, fenced.
`leaks.ts` runs a call written as words; `check.ts` looks at every answer last. A wrong answer goes in `ai-said.test.ts`.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`. `library.ts` finds an answer's sources by the words and numbers it repeats (`ai_knowledge_use`).

## Data tools and cards

The model gets the API-keys door's tools (`portal.door`, as the person); with `ai.actions.run` the change ones too. `edit-tool.ts`: a question that changes a record brings its tool. `route-tool.ts`: an order ("add a holiday") brings a tool made from the route that does it, and `more_tools` finds one by the job's words; of its own tools a plain look-up gets only those it needs (`meant.ts`; any order gets all, "open the 2nd email" no form to fill); `again.ts` takes away a tool that led nowhere twice; `templates/client/test/ai-budget.test.ts` holds what one question sends; one that only describes an ordered change is asked once to do it. Sender addresses, email kinds and domain checks (core-http `ownSetup`) always wait on a card; keys, new domains and who approves stay people's. A change whose route has an `undo` runs at once with an Undo (`ai.act_mode`, core-http `person-act.ts`); any other is a card with why it waits and its right. Where the company has each change wait (`ask`), a card says before and after, its press keeps the Undo, and "Always" lets one kind (a route, `always.ts`, kept in `ai_people.prefs`) run for that person until they take it back; it never loosens another reason to wait. Once a chat read a stranger's words (core-http `fromOutside`: by address, or a row marked `outside`), every change waits; so does one an automation listens to. `ai.data_access` (on) with
`ai.data.read` (everyone) adds record tools; off, guides only, and no name is looked up either. A route marked `ai: 'never'` is closed, reads too. `templates/client/test/ai-locks.test.ts` tries every route both ways and fails when one a person is refused opens through AI. The person's role decides what AI may do in a section (`portal.sections()`); `ai.sections` only holds it lower (`read`, `ask`), `ai.modules_off` shuts it, with the form open on its pages, and `ai.act_mode` `suggest` takes every change away. Never `ai`, `mcp`; a setting goes by its part's rule; masked, no files or exports, unless personal access is on and held. Tools the question names or means (`meant.ts`) come first, with their section's others; a location goes by name. The record on the page is read first (`here.ts`), alone unless the question wants its story. Eight calls, 40 KB, 100 rows a turn, fenced; `answers.ts` cuts long lists, writes cents as money; `amounts.ts` stops a price 100 times off; `cards.ts` drops DELETEs, approval answers, set-up, protected and off sections and shows an email whole, its files by name; `whole.ts` lists any other change field by field.
What a small model writes is put as the list or route takes it (`look-meant.ts`, `as-meant.ts`): a plural, a name for an id or an address (a hidden address is never matched), and rows added up by code, by kind and for the period the question names.
`build.ts`, `routes-flow.ts`: an automation from their words. Its card takes missing answers and practises it; a press switches it on (without `automations.manage` through Approvals; a stranger's words leave a draft).
`ai_acts` holds a row a change: `POST /cards/run` and `/cards/undo` take its id, run the server's copy once as the person (`via: 'ai'`) or hold it in Approvals. What it has no queries left for, the browser sends (`turn.ts`), judged anew. Undo refuses a record changed since.
`verbs.ts` holds its own verbs: code picks the place (`places.ts`); after outside words only links. A missing right becomes a ready request (`needs.ts`); `who-may.ts`: who opens a page. `more.ts` names every other tool and brings the one asked for.
`pieces.ts` and `piece-*.ts`: only `ask_person` and `remember` are the model's tools; code picks the rest: a tick list, a plan, side by side, Download. None changes anything.
The browser keeps the chat sealed (`/ui/keep.js`) until sign-out or 12 hours.
`open-form.ts`: the page's open form goes with each question (`/ui/ai-form.js`; no secret, no field that saves as it changes), and `fill_form` writes into it. `point.ts` only marks a button (`/ui/ai-point.js`). The star (`/ui/ai-star.js`) is the pointer (`/ui/ai-hand.js`): a press on the page stops it. `go.tour` walks past up to five pages (`/ui/ai-tour.js`). `mail-design.ts`: an email's design as Mail's blocks, by `/ui/ai-mail.js`; for many an unstarted campaign (`campaign.ts`). `doc-lines.ts`: a quote's or invoice's lines as one field. `price-fill.ts`, for AI's own draft: a price nobody gave is the list's (`/api/crm/price-list`), else 0 and said. `here.ts` reads an email or a form's entry on the page whole.
`views.ts` and `reports.ts` make blocks (figure, ranking, list, record) of each read; the model picks up to three by a marker (`view-book.ts`).
`trace.ts`: a trace a question, no content.

## The model list

Every 6 h (no key: daily) `ai.models.refresh`: https CDN price file (an unknown `schema` or half gone changes nothing) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total).

Each model has its thinking levels (`efforts.ts`) from the CDN file; any other moves to the nearest. `pick.ts`: the list people choose from. `adapters.ts`, `adapter-*`: each provider's way to speak.
Calls on a client's key go by the binding's `gateway().run` (a plain fetch gets 401), or straight to the provider when the gateway refuses that sign-in; what a guardrail stops goes no further.
`ai.limits.keys[<key id>]`: a key's own monthly limit (0 pauses it); without one, the portal's.
Auto (`auto.ts`): an empty slot takes the newest fast or strong model of a key not paused, else Workers AI's.
`/ai/activity/<id>`, any call: its whole chat (`GET /calls/:id/chat`), each question's steps and rights read when unfolded (`/calls/:id/story`); words for who asked or `ai.logs.export`. Activity counts a question once (`ai_calls.q`; `ask`: its first 120 characters, if text is kept) and reads `ai_acts` for what came of it.

## Limits

A paid call too big for what is left first thinks less (`door.ts` `easier`). A provider that is busy or down is asked once more; then the best other that costs no more answers, two built-in ones last. On a list whose rows say `data-see` (core-module `ai-see.ts`: invoices, quotes, deals, tasks) the opening screen draws them (`/ui/ai-sees.js`) with no call; any other list is read from its links, dates and marks (`/ui/ai-any.js`; `templates/client/test/page-rows.test.ts` fails on a page it cannot read); a press sends the chosen rows' ids, never their names (a stranger's words). A person picks how Ask AI opens under Your style (cookie `oltrem_ai_way`: `b` and `c` load `/ui/ai-still.js` in place of `ai-star.js`), and takes back each "Always" there. Whoever was passed over goes with the answer (`road.ts`, `/ui/ai-road.js`): each provider, what stopped it, and the press that mends it for who may. A picture is read with the least thinking and 25 seconds a model; one whose thinking is only on or off (Gemma) thinks in a streamed answer alone, on Auto not after a tool's answer or for a short plain order. `why.ts` names the reason, from its documented answers, and `mend.ts` the page that mends it; the provider's own words are never kept. `ai.limits`: money and counts a day and a month, for the portal, a person, a feature and a key; `freeShare`: the percent of the daily built-in allowance one person may use. `ai.month_ceiling`, the platform provider's, caps the portal's month. `ai.dlp` takes card and ID numbers out before a call (`scrub.ts`: the check digit decides; a photo goes as it is). A service that left three questions unanswered in two hours fails the check `ai.answers`, one with a dead key or no credit after two.

## Personal data

`personal` finds, by address, a person's calls (with their kept text and question logs in the bucket), changes, titles, notice, instructions, knowledge, and gaps or errors naming them. Text is kept `ai.text_days`: the daily `ai.prune` blanks titles and call text and deletes gaps past that, a change's Undo past 7 days (its words past one), instruction versions beyond 20; not while Keep everything is on. Usage past 400 days and errors past 90 go to the log archive.
