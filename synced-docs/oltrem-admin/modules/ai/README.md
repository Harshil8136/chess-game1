# @oltrem/ai

The portal's own AI: Cloudflare's Workers AI by default, another provider only with a key the
company added, every call through AI Gateway and inside spending limits no call can pass. Tables in `AI_DB`. An add-on (part `ai`, on from the start), in the sidebar group **AI**.

## Pages (one set of tabs; the kit adds its Settings tab last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | everyone: a question, its answer with sources, your earlier questions |
| Activity | `/ai/activity` | figures, chart, calls; all with `ai.logs.read`; CSV with `ai.logs.export` |
| Models | `/ai/models` | `ai.usage.read`: a card per slot: model, price; `ai.settings.manage` changes it |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: library items, questions AI could not answer |
| Limits | `/ai/limits` | `ai.settings.manage`: limits table (`ai.budget.manage` to change), feature switches, a switch per section (`GET /settings` `sections`, from the portal's GET routes), one Save sending only what changed; company instructions with a Test box |

Pages: `src/pages.tsx` (the list) and one `pages-<page>.tsx` each; they use the module's API and save `ai.limits`, `ai.features`, `ai.modules_off` and `ai.slots` through the kit's `PUT /api/settings/values/:key` as the signed-in person. Off: a band says so.

## Routes under `/api/ai`

`POST /ask` (answer, `call`, `conv`, `cost`, `model`, `sources`; header `x-ai-used` 0 to 100; NDJSON with `accept: application/x-ndjson`),
`GET /boot`, `GET /activity`, `POST /people/ack`, `POST /calls/:id/vote`, `GET /convs`, `GET /convs/:id`,
`GET /calls`, `GET /calls.csv`, `GET /usage`, `GET /models`, `GET /settings`, `GET|POST /knowledge`,
`PATCH /knowledge/:id`, `GET /gaps`, `GET|POST /prompts`, `POST /prompts/:id/restore`,
`POST /prompts/test`, and `GET /status`, `GET /meters`.

## Asking

The base prompt, then the company, feature and person layers (newest from `ai_prompts`),
then the top five knowledge passages (at most 2,000 tokens) as data, never instructions.
The person's layer comes first; the company's instructions win. The passages and the
page title go in a separate message right after the system one, inside a fixed fence line that is
stripped from library text. `/calls.csv` needs `ai.logs.export`, and everyone's calls need `ai.logs.read` too; `/calls` says `mayExport`.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`.

## Data tools and cards

The model gets the API-keys door's tools (`portal.door`, as the person): `guide`,
`list_endpoints`, `read`, find and list actions; with `ai.actions.run` also `change` and the change actions. A change whose route has an `undo` runs at once with an Undo (`ai.act_mode`, core-http `person-act.ts`); any other is a card with why it waits and the right it uses. Once a chat read words from outside (any path core-http's `fromOutside` does not list as staff's), every change waits. `ai.data_access` (on) with
`ai.data.read` (everyone) adds record tools; off, guides only. Never `ai.modules_off`, `ai`, `mcp`; masked
unless personal access is on and held. Tools the question names come first, with their section's others. Eight calls, 40 KB, 100 rows a turn, fenced;
`ai_calls.reads`: ids. `cards.ts` drops DELETEs, approval answers, set-up, protected and off sections and shows an email whole.
`ai_acts` holds a row a change: `POST /cards/run` and `/cards/undo` take its id, run the server's own copy once as the person (`via: 'ai'`) or hold it in Approvals; a press with no clear answer is never run again. Undo refuses when someone changed the record since. Neither these nor `/ask` take an API key.
Each question leaves one trace object in the bucket (`trace.ts`: steps, rights checked, tokens; names and counts, never content).

## The model list

Daily `ai.models.refresh`: https CDN price file (100 KB, validated) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total). `mailAi(door, caller)`: Mail's hook.

Auto (`src/auto.ts`): an empty slot takes the newest fast (quick, writer) or strong (thinker)
model of a keyed provider, else Workers AI's first of `PREFERRED_CHAT` (Gemma 4 26B, tested on the portal's own questions). A page's `ai` (`AiPage`) puts its review prompts
first; any change fires `oltrem:ai-changed`, which redraws the page.
`/ai/activity?call=<id>` (`GET /calls/:id/story`): one call in full. Filters: `?days` (7, 14, 30), `?who` (the answer's `people`), `?before` (its `next`).

## Personal data

`personal` finds, by address, a person's calls (with their kept text and question logs in the bucket), changes, titles, notice, instructions, knowledge, and gaps or errors naming them. Text is kept `ai.text_days`: the daily `ai.prune` blanks titles and call text and deletes gaps past that, a change's Undo past 7 days (its words past one), usage rows past 400 days, errors past 90 and instruction versions beyond 20 (200 rows a table a run); 0 days stores no title.

## Files

`door.ts` (the one door), `meter.ts` (limits), `kit.ts` (who asks), `auto.ts` (Auto); the other
files are named for what they hold.
