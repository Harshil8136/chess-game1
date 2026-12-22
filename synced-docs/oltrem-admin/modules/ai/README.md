# @oltrem/ai

The portal's own AI: Workers AI by default, another provider with a key the
company added, every call inside spending limits. Tables in `AI_DB`. An add-on (part `ai`, on from the start), in the sidebar group **AI**.

## Pages (one set of tabs, its own Settings last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | everyone: a question, its answer with sources, your earlier questions |
| Activity | `/ai/activity` | your questions (everyone’s with `ai.logs.read`), figures, charts, Find; `?view=changes` lists what AI changed, with Undo; `/ai/activity/<call id>` is one question’s steps; CSV with `ai.logs.export` |
| Models | `/ai/models` | `ai.usage.read`: the model of each job, a price line a provider; `ai.settings.manage` changes a job, `ai.budget.manage` a key's monthly limit |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: the library, how often each item answered, Try it, questions to answer |
| Settings | `/ai/settings` | `ai.settings.manage`: how AI acts, a board of what each role gets by section (`reachOf`, never stored), spending (`ai.budget.manage`), features, privacy, instructions with a Test; the provider’s part for them alone. Each choice saves itself |

Pages: `src/pages.tsx` (the list) and one `pages-<page>.tsx` each; they use the module's API and save settings through the kit's `PUT /api/settings/values/:key` as the signed-in person. `/ai/usage`, `/logs`, `/limits`, `/actions` and `/settings/section/ai` open the page that took their place.

## Routes under `/api/ai`

`POST /ask` (answer, `call`, `conv`, `cost`, `model`, `sources`; header `x-ai-used` 0 to 100; NDJSON with `accept: application/x-ndjson`),
`GET /boot`, `GET /pick` (the chat's model picker, `ai.models.edit`), `GET /start` (the chat's empty screen), `GET /reach` (what AI may do for the caller), `GET /cards`, `GET /cards/:id`, `POST /cards/skip`, `GET /activity`, `GET /changes`, `POST /people/ack`, `POST /calls/:id/vote`, `GET /convs`, `GET /convs/:id`,
`GET /calls`, `GET /calls.csv`, `GET /usage`, `GET /models`, `GET /settings`, `GET|POST /knowledge`,
`PATCH|DELETE /knowledge/:id`, `POST /knowledge/:id/restore`, `/knowledge/try`, `/knowledge/tidy`, `GET /gaps`, `GET|POST /prompts`, `POST /prompts/:id/restore`,
`POST /prompts/test`, `POST /shared`, `GET /shared/:id` (a chat sent with a request), and `GET /status`, `GET /meters`.

## Asking

The base prompt, the company, feature and person layers (newest from `ai_prompts`),
then the top five knowledge passages (at most 2,000 tokens) as data, never instructions.
The person's layer comes first; the company's win. The passages and the
page title go in the next message, inside a fence line stripped from library text. `/calls.csv` needs `ai.logs.export`, and everyone's calls need `ai.logs.read` too; `/calls` says `mayExport`.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`. `library.ts` decides by the words and numbers an answer repeats which items it used: those are its sources and count in `ai_knowledge_use`. A deleted item can be put back for 30 days.

## Data tools and cards

The model gets the API-keys door's tools (`portal.door`, as the person): `guide`,
`list_endpoints`, `read`, find and list actions; with `ai.actions.run` also `change` and the change actions. A change whose route has an `undo` runs at once with an Undo (`ai.act_mode`, core-http `person-act.ts`); any other is a card with why it waits and the right it uses. Once a chat read words from outside (not staff's by core-http's `fromOutside`), every change waits. `ai.data_access` (on) with
`ai.data.read` (everyone) adds record tools; off, guides only. The person's role decides what AI may do in a section (`portal.sections()`); `ai.sections` only holds it lower (`read`, `ask`), `ai.modules_off` shuts it, and `ai.act_mode` `suggest` takes every change away. Never `ai`, `mcp`; a setting goes by its own part's rule, so AI cannot loosen its own; masked,
and files and exports refused, unless personal access is on and held. Tools the question names come first, with their section's others. Eight calls, 40 KB, 100 rows a turn, fenced; `answers.ts` cuts long lists and writes cents out as money;
`ai_calls.reads`: ids. `cards.ts` drops DELETEs, approval answers, set-up, protected and off sections and shows an email whole.
`ai_acts` holds a row a change: `POST /cards/run` and `/cards/undo` take its id, run the server's own copy once as the person (`via: 'ai'`) or hold it in Approvals; a press with no clear answer is never run again. `/cards` lists the caller's own waiting changes of the last day; `/cards/skip` sets one aside or brings it back. Undo refuses when someone changed the record since. No API key here or at `/ask`. A link in an answer to a page the portal does not have (`portal.page`) stays as its words.
`verbs.ts` holds its own verbs (open a page, search, connect, fill a form, check a problem, ask, undo): code picks the place (`places.ts`, the client's `screens.places()`) and writes the end; after outside words it only links. A missing right becomes `need`, a request made ready (`needs.ts`). `more_tools` and `use_tool` reach any other section.
The chat streams the model, `why` another answered, thinking, and each step (`steps.ts`) with its right and time.
`views.ts` and `reports.ts` make blocks (figure, ranking, list, record) of what each read gave; the model picks up to three by a marker (`view-book.ts`), the portal fills them. `business_report` reads every report the person may.
Each question leaves one trace object in the bucket (`trace.ts`: steps, rights checked, tokens; names and counts, never content).

## The model list

Daily `ai.models.refresh`: https CDN price file (100 KB; an unknown `schema`, or one with half its models gone, changes nothing) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total). `mailAi(door, caller)`: Mail's hook.

Each model carries the thinking levels it takes (`effort`, `efforts.ts`): data from the CDN file, so a level is never guessed; one a model does not take moves to the nearest. `pick.ts` is the one list people choose from (chat and Models page). `adapters.ts` and its `adapter-*` files speak each provider's way.
A list an older kit wrote (`LIST_SHAPE`) is read again at the next tick. Calls on a client's key go by the binding's `gateway().run` (a plain fetch gets 401), or straight to the provider when the gateway refuses its own sign-in (401); what a guardrail or a data-loss rule stops goes nowhere else.
`ai.limits.keys[<key id>]`: a key's own monthly limit (0 pauses it); without one, the portal's.
Auto (`src/auto.ts`): an empty slot takes the newest fast (quick, writer) or strong (thinker)
model of a provider whose key is not paused, else Workers AI's first of `PREFERRED_CHAT` (Gemma 4 26B).
`/ai/activity/<id>` (`GET /calls/:id/story`, any call of the question): each step on one clock, the rights checked, changes, the chat; words only for who asked or `ai.logs.export`. Activity counts a question once (`ai_calls.q`; `ask`: its first 120 characters, if text is kept) and reads `ai_acts` for what came of it. Filters: `?days` (7, 14, 30), `?who`, `?outcome`, `?find`, `?before` (the answer's `next`).

## Limits

`ai.limits`: money and counts a day and a month, for the portal, a person, a feature and a key; `freeShare` is the most of the daily built-in allowance one person may use (percent). `ai.month_ceiling`, the platform provider's, caps the portal's month. `ai.dlp` takes card and ID numbers out before a call (`scrub.ts`: the check digit decides, so phones and amounts stay).

## Personal data

`personal` finds, by address, a person's calls (with their kept text and question logs in the bucket), changes, titles, notice, instructions, knowledge, and gaps or errors naming them. Text is kept `ai.text_days`: the daily `ai.prune` blanks titles and call text and deletes gaps past that, a change's Undo past 7 days (its words past one), usage rows past 400 days, errors past 90 and instruction versions beyond 20 (200 rows a table a run); 0 days stores no title.

## Files

`door.ts` (the one door), `meter.ts` (limits), `kit.ts` (who asks), `auto.ts` (Auto); the other
files are named for what they hold.
