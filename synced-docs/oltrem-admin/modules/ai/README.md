# @oltrem/ai

The portal's own AI: Workers AI by default, another provider with a key the
company added, every call inside spending limits. Tables in `AI_DB`. An add-on (part `ai`, on from the start).

## Pages (one set of tabs, its own Settings last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | `ai.assistant.run`: a question, its answer, past chats; `/ai/style` your own words |
| Activity | `/ai/activity` | your questions (everyone’s: `ai.logs.read`), charts, Find; `?view=changes`: what AI changed, with Undo; `?view=can`: what AI can do for you (`can.ts`) |
| Models | `/ai/models` | `ai.usage.read`: the model of each job, a price line a provider; `ai.settings.manage` changes a job, `ai.budget.manage` a key's monthly limit |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: the library, how often each item answered, Try it, questions to answer |
| Settings | `/ai/settings` | `ai.settings.manage`: how AI acts, what each role gets by section (`reachOf`), spending (`ai.budget.manage`), features, privacy, instructions with a Test |

## Routes under `/api/ai`

Write a route with `routesOf(kit)` (`kit.ts`), a query with `` sql(db)`…` `` and several at once with `trip` (`sql.ts`), a panel button with `ai-kit.js`.
Beside each route's `summary`: `POST /ask` answers `call`, `conv`, `cost`, `model` and `sources`, the header `x-ai-used` (0 to 100), and NDJSON with `accept: application/x-ndjson`; `POST /file` gives a file's words for `files` of `/ask`; `GET /reach?parts` sorts what AI may do by part; `GET /convs?find=` searches, `/convs/:id` gives the last six exchanges.

## Asking

`scrub.ts` takes a typed key out before anything keeps or sends it. The base prompt and the company, feature and person layers,
then five knowledge passages, or a small library whole, as data.
The company's layer wins. The page title and a file's words (`file.ts`; never kept, every change waits from then on)
go in the next message, fenced. `/calls.csv` for everyone also needs `ai.logs.read`.
`leaks.ts` runs a call written as words; `check.ts` looks at every answer last. A wrong answer goes in `ai-said.test.ts` first.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`. `library.ts` finds an answer's sources by the words and numbers it repeats (`ai_knowledge_use`).

## Data tools and cards

The model gets the API-keys door's tools (`portal.door`, as the person); with `ai.actions.run` the change ones too. A change whose route has an `undo` runs at once with an Undo (`ai.act_mode`, core-http `person-act.ts`); any other is a card with why it waits and its right. Once a chat read a stranger's words (core-http `fromOutside`: by address, or a row marked `outside`), every change waits; so does one an automation listens to. `ai.data_access` (on) with
`ai.data.read` (everyone) adds record tools; off, guides only. The person's role decides what AI may do in a section (`portal.sections()`); `ai.sections` only holds it lower (`read`, `ask`), `ai.modules_off` shuts it, and `ai.act_mode` `suggest` takes every change away. Never `ai`, `mcp`; a setting goes by its part's rule; masked, no files or exports, unless personal access is on and held. Tools the question names or means (`meant.ts`) come first, with their section's others; a location goes by name. The record on the page is read first (`here.ts`), alone unless the question wants its story. Eight calls, 40 KB, 100 rows a turn, fenced; `answers.ts` cuts long lists, writes cents as money; `amounts.ts` stops a price 100 times off;
`ai_calls.reads`: ids. `cards.ts` drops DELETEs, approval answers, set-up, protected and off sections and shows an email whole, its files by name; `whole.ts` lists any other change field by field, ids by name, addresses and switches first.
`build.ts`, `routes-flow.ts`: an automation from their words. Its card has the Automations module draft it, takes the missing answers and practises it, and one press switches it on (without `automations.manage` through Approvals; after a stranger's words it stays a draft). `mend` puts another value in the step that broke and replays the runs that failed.
`ai_acts` holds a row a change: `POST /cards/run` and `/cards/undo` take its id, run the server's copy once as the person (`via: 'ai'`) or hold it in Approvals. What it has no queries left for, the browser sends after it (`turn.ts`), judged anew. `/cards`: the caller's waiting ones of the last day; `/cards/skip` sets one aside or back. Undo refuses a record changed since. No API key here or at `/ask`.
`verbs.ts` holds its own verbs: code picks the place (`places.ts`); after outside words it only links. A missing right becomes a ready request (`needs.ts`); `who-may.ts`: who opens a page. `more_tools`, `use_tool`: any other section.
`pieces.ts` and `piece-*.ts`: only `ask_person` and `remember` are tools of the model; code picks the rest from the calls made. Three or more changes of one kind are a list to tick, others a plan; two or three records of a kind stand side by side; a list with an export has Download. No piece runs a change by itself.
The browser keeps the chat and its reads sealed (`/ui/keep.js`, `GET /api/iam/me/keep`): sign-out, the sign-in's end and 12 hours wipe them; a copy decides no right. A deleted chat can show till then.
`open-form.ts`: the form open on the page goes with each question (`/ui/ai-form.js`; never a secret, nor a field that saves as it changes), and `fill_form` writes into it: whole fields or a few words, never pressing Save or Send. Words typed since stay the person's. `mail-design.ts`: an email's design as Mail's blocks, which `/ui/ai-mail.js` puts on the draft. `doc-lines.ts`: a quote's or invoice's lines as one field, a row a line; the editor (`/ui/doc-editor.js`, `oltremFields`) keeps what a line already holds, finds the customer and fills a missing price from the price list. `price-fill.ts` does the same for a draft AI makes itself: a price neither the person nor a record gave is the list's (`GET /api/crm/price-list`), else 0 and said. `here.ts` reads an email or a form's entry on the page whole.
`views.ts` and `reports.ts` make blocks (figure, ranking, list, record) of each read; the model picks up to three by a marker (`view-book.ts`). `business_report` reads the reports.
`trace.ts`: one trace a question in the bucket, never its content.

## The model list

Every 6 h (no key: daily) `ai.models.refresh`: https CDN price file (100 KB; an unknown `schema` or half gone changes nothing) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total). `mailAi(door, caller)`: Mail's hook.

Each model carries the thinking levels it takes (`efforts.ts`), from the CDN file; any other moves to the nearest. `pick.ts` is the list people choose from. `adapters.ts` and its `adapter-*` files speak to each provider.
Calls on a client's key go by the binding's `gateway().run` (a plain fetch gets 401), or straight to the provider when the gateway refuses that sign-in; what a guardrail or data-loss rule stops goes nowhere else.
`ai.limits.keys[<key id>]`: a key's own monthly limit (0 pauses it); without one, the portal's.
Auto (`src/auto.ts`): an empty slot takes the newest fast or strong model of a provider whose key is not paused, else Workers AI's.
`/ai/activity/<id>`, any call: its whole chat (`GET /calls/:id/chat`), each question's steps and rights read when unfolded (`/calls/:id/story`); words only for who asked or `ai.logs.export`. Activity counts a question once (`ai_calls.q`; `ask`: its first 120 characters, if text is kept) and reads `ai_acts` for what came of it.

## Limits

A paid call that does not fit in what is left thinks a level less before the built-in model answers in its place (`door.ts` `easier`). `ai.limits`: money and counts a day and a month, for the portal, a person, a feature and a key; `freeShare` is the most of the daily built-in allowance one person may use (percent). `ai.month_ceiling`, the platform provider's, caps the portal's month. `ai.dlp` takes card and ID numbers out before a call (`scrub.ts`: the check digit decides, phones and amounts stay).

## Personal data

`personal` finds, by address, a person's calls (with their kept text and question logs in the bucket), changes, titles, notice, instructions, knowledge, and gaps or errors naming them. Text is kept `ai.text_days`: the daily `ai.prune` blanks titles and call text and deletes gaps past that, a change's Undo past 7 days (its words past one), usage rows past 400 days, errors past 90 and instruction versions beyond 20 (200 rows a table a run).
