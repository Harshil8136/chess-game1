# @oltrem/ai

The portal's own AI: Workers AI by default, another provider with a key the
company added, every call inside spending limits. Tables in `AI_DB`. An add-on (part `ai`, on from the start), in the sidebar group **AI**.

## Pages (one set of tabs, its own Settings last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | `ai.assistant.run`: a question, its answer, past chats; `/ai/style` your own words |
| Activity | `/ai/activity` | your questions (everyone’s: `ai.logs.read`), charts, Find; `?view=changes`: what AI changed, with Undo; `?view=can` (shown first when nobody asked yet): what AI can do for you (`can.ts`); `/ai/activity/<call id>` is one question’s steps; CSV with `ai.logs.export` |
| Models | `/ai/models` | `ai.usage.read`: the model of each job, a price line a provider; `ai.settings.manage` changes a job, `ai.budget.manage` a key's monthly limit |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: the library, how often each item answered, Try it, questions to answer |
| Settings | `/ai/settings` | `ai.settings.manage`: how AI acts, a board of what each role gets by section (`reachOf`, never stored), spending (`ai.budget.manage`), features, privacy, instructions with a Test; the provider’s part for them alone. |

Pages: `src/pages.tsx` (the list) and one `pages-<page>.tsx` each; they save settings as the person, by `PUT /api/settings/values/:key`. `/ai/usage`, `/logs`, `/limits`, `/actions` and `/settings/section/ai` open the page that took their place.

## Routes under `/api/ai`

`POST /ask` (answer, `call`, `conv`, `cost`, `model`, `sources`; header `x-ai-used` 0 to 100; NDJSON with `accept: application/x-ndjson`), `POST /file` (a file's words, for `files` of `/ask`),
`GET /boot`, `GET /pick` (the chat's model picker, `ai.models.edit`), `GET /start` (the chat's empty screen), `GET /reach` (what AI may do for the caller; `?parts`: by part), `GET /cards`, `GET /cards/:id`, `POST /cards/skip`, `GET /activity`, `GET /changes`, `POST /people/ack`, `POST /calls/:id/vote`, `GET /convs` (`?find=`), `GET /convs/:id` (its last six exchanges),
`GET /calls`, `GET /calls.csv`, `GET /usage`, `GET /models`, `GET /settings`, `GET|POST /knowledge`,
`PATCH|DELETE /knowledge/:id`, `POST /knowledge/:id/restore`, `/knowledge/try`, `/knowledge/tidy`, `GET /gaps`, `GET|POST /prompts`, `POST /prompts/:id/restore`,
`POST /prompts/test`, `POST /shared`, `GET /shared/:id` (a chat sent with a request), and `GET /status`, `GET /meters`.

## Asking

`scrub.ts` takes a typed key out before anything keeps or sends it. The base prompt, the company, feature and person layers,
then five knowledge passages met by how a word starts, or a small library whole, as data, never instructions.
The company's layer wins. The page title and a file's words (`file.ts`; never kept, every change waits from then on)
go in the next message, fenced. `/calls.csv` for everyone also needs `ai.logs.read`.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`. `library.ts` finds the items an answer used by the words and numbers it repeats: its sources, counted in `ai_knowledge_use`. A deleted item comes back for 30 days.

## Data tools and cards

The model gets the API-keys door's tools (`portal.door`, as the person); with `ai.actions.run` the change ones too. A change whose route has an `undo` runs at once with an Undo (`ai.act_mode`, core-http `person-act.ts`); any other is a card with why it waits and its right. Once a chat read a stranger's words (core-http `fromOutside`: by address, or a row marked `outside`), every change waits; so does one an automation listens to. `ai.data_access` (on) with
`ai.data.read` (everyone) adds record tools; off, guides only. The person's role decides what AI may do in a section (`portal.sections()`); `ai.sections` only holds it lower (`read`, `ask`), `ai.modules_off` shuts it, and `ai.act_mode` `suggest` takes every change away. Never `ai`, `mcp`; a setting goes by its part's rule; masked,
and files and exports refused, unless personal access is on and held. Tools the question names or means (`meant.ts`) come first, with their section's others; a location goes by name. The record on the page is read first (`here.ts`), alone unless the question wants its story. Eight calls, 40 KB, 100 rows a turn, fenced; `answers.ts` cuts long lists, writes cents as money; `amounts.ts` stops a price 100 times off;
`ai_calls.reads`: ids. `cards.ts` drops DELETEs, approval answers, set-up, protected and off sections and shows an email whole.
`ai_acts` holds a row a change: `POST /cards/run` and `/cards/undo` take its id, run the server's copy once as the person (`via: 'ai'`) or hold it in Approvals. What an answer has no queries left for, the browser sends after it (`turn.ts`), judged anew. `/cards`: the caller's waiting ones of the last day; `/cards/skip` sets one aside or back. Undo refuses a record changed since. No API key here or at `/ask`. A link to a page the portal lacks stays as its words.
`verbs.ts` holds its own verbs (open a page, search, connect, fill a form, check a problem, ask, undo): code picks the place (`places.ts`, `screens.places()`); after outside words it only links. A missing right becomes a ready request (`needs.ts`). `more_tools` and `use_tool` reach any other section.
The chat streams the model, `why` another answered, thinking, and each step (`steps.ts`).
`views.ts` and `reports.ts` make blocks (figure, ranking, list, record) of what each read gave; the model picks up to three by a marker (`view-book.ts`), the portal fills them. `business_report` reads every report the person may.
Each question leaves one trace in the bucket (`trace.ts`: steps, rights, tokens; never content).

## The model list

Every 6 h (no key: daily) `ai.models.refresh`: https CDN price file (100 KB; an unknown `schema` or half gone changes nothing) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total). `mailAi(door, caller)`: Mail's hook.

Each model carries the thinking levels it takes (`effort`, `efforts.ts`): data from the CDN file; one a model does not take moves to the nearest. `pick.ts` is the list people choose from. `adapters.ts` and its `adapter-*` files speak to each provider.
Calls on a client's key go by the binding's `gateway().run` (a plain fetch gets 401), or straight to the provider when the gateway refuses its own sign-in (401); what a guardrail or a data-loss rule stops goes nowhere else.
`ai.limits.keys[<key id>]`: a key's own monthly limit (0 pauses it); without one, the portal's.
Auto (`src/auto.ts`): an empty slot takes the newest fast (quick, writer) or strong (thinker)
model of a provider whose key is not paused, else Workers AI's first of `PREFERRED_CHAT` (Gemma 4 26B).
`/ai/activity/<id>`, any call: its whole chat (`GET /calls/:id/chat`), each question's steps and rights read when unfolded (`/calls/:id/story`); words only for who asked or `ai.logs.export`. Activity lists chats and counts a question once (`ai_calls.q`; `ask`: its first 120 characters, if text is kept) and reads `ai_acts` for what came of it. Filters: `?days` (7, 14, 30), `?who`, `?outcome`, `?find`, `?before` (the answer's `next`).

## Limits

`ai.limits`: money and counts a day and a month, for the portal, a person, a feature and a key; `freeShare` is the most of the daily built-in allowance one person may use (percent). `ai.month_ceiling`, the platform provider's, caps the portal's month. `ai.dlp` takes card and ID numbers out before a call (`scrub.ts`: the check digit decides, phones and amounts stay).

## Personal data

`personal` finds, by address, a person's calls (with their kept text and question logs in the bucket), changes, titles, notice, instructions, knowledge, and gaps or errors naming them. Text is kept `ai.text_days`: the daily `ai.prune` blanks titles and call text and deletes gaps past that, a change's Undo past 7 days (its words past one), usage rows past 400 days, errors past 90 and instruction versions beyond 20 (200 rows a table a run).

## Files

`door.ts` (the one door), `meter.ts` (limits), `kit.ts` (who asks).
