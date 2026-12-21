# @oltrem/ai

The portal's own AI: Cloudflare's Workers AI by default, another provider only with a key the
company added, every call through AI Gateway and inside spending limits no call can pass. Its tables live in `AI_DB`, the second database. An add-on (part `ai`, off at first), in the sidebar group **AI**.

## Pages (one set of tabs; the kit adds its Settings tab last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | everyone: a question, its answer with sources, your earlier questions |
| Usage | `/ai/usage` | `ai.usage.read`: every limit set, with what is spent ($0.00 before a first call); spend this month by feature and model, and by person only with `ai.logs.read` (everyone's history) |
| Logs | `/ai/logs` | your own calls; all with `ai.logs.read`; CSV with `ai.logs.export` |
| Models | `/ai/models` | `ai.usage.read`: slots, models and prices; `ai.settings.manage` picks each slot's model |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: library items, questions AI could not answer |
| Limits | `/ai/limits` | `ai.settings.manage`: spending limits (`ai.budget.manage` to change), feature switches, sections AI may not read; instructions with a Test box |

Pages: `src/pages.tsx` (the list), `pages-use.tsx`, `pages-models.tsx`, `pages-limits.tsx`, `pages-teach.tsx`; they read the module's API and save `ai.limits`, `ai.features`, `ai.modules_off` and `ai.slots` through the kit's `PUT /api/settings/values/:key` as the signed-in person. The simple switches are on the kit's Settings tab. A portal that is off says so in a band.

## Routes under `/api/ai`

`POST /ask` (answer, `call`, `conv`, `cost`, `model`, `sources`; header `x-ai-used` 0 to 100),
`GET /boot`, `POST /people/ack`, `POST /calls/:id/vote`, `GET /convs`, `GET /convs/:id`,
`GET /calls`, `GET /calls.csv`, `GET /usage`, `GET /models`, `GET /settings`, `GET|POST /knowledge`,
`PATCH /knowledge/:id`, `GET /gaps`, `GET|POST /prompts`, `POST /prompts/:id/restore`,
`POST /prompts/test`, and `GET /status`, `GET /meters`. Nothing deletes knowledge; keys stay on the Providers page.

## Asking

The base prompt, then the company, feature and person layers (newest from `ai_prompts`),
then the top five knowledge passages (at most about 2,000 tokens) as data, never instructions.
The person's own layer comes first and says the company's instructions win. The passages and the
page title go in a separate message right after the system one, inside a fixed fence line that is
stripped from library text. `/calls.csv` needs `ai.logs.export`, and everyone's calls need `ai.logs.read` too; `/calls` says `mayExport`.
A reply starting `NO_ANSWER:` loses it and counts in `ai_gaps`.

## Data tools and cards

With `ai.data_access` and `ai.data.read`, the model gets `search` and `read` (GET routes, never
`ai.modules_off` or the never paths), called as the person through the template's `portal` option (`portal.ts`) and masked unless personal access is on and held. Six calls, 40 KB, 100 rows a turn,
fenced as data; `ai_calls.reads` keeps ids. With `ai.actions.run` a reply may end in `CARDS:`
and a JSON list; `cards.ts` drops DELETEs, approval answers, protected and `ai.modules_off`
sections. `POST /cards/run` runs a card as the person (`via: 'ai'`), practises it, or files mail,
money and held fields in Approvals; capped daily.

## The model list

Daily `ai.models.refresh`: https CDN price file (100 KB, validated) + providers' lists (no redirects)
into KV `ai:models` (only on change). `alert`: retire and >20% price notices (3, then a total). `mailAi(door, caller)`: Mail's hook.

## Personal data

`personal` finds, by address, a person's calls, conversation titles, notice and instructions for a privacy request. Questions are kept `ai.text_days`: the daily `ai.prune` blanks `ai_convs.title` and deletes `ai_gaps` older than that, and with 0 days no title is stored.

## Files

`door.ts` (the one door), `meter.ts` (limits), `ask.ts`, `kit.ts` (who asks), `routes-me.ts`,
`routes-admin.ts`, `routes-view.ts`, `privacy.ts`, `settings.ts`, `models.ts`, `log.ts`, `prompts.ts`, `tools.ts`, `cards.ts`, `routes-cards.ts`, `portal.ts`.
