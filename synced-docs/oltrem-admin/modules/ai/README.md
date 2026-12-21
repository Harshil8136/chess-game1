# @oltrem/ai

The portal's own AI: Cloudflare's Workers AI by default, another provider only with a key the
company added, every call through AI Gateway and inside spending limits no call can pass. Its
tables live in `AI_DB`, the portal's second database. It is an add-on (part `ai`, off at first),
in its own sidebar group **AI**.

## Pages (one set of tabs; the kit adds its Settings tab last)

| Tab | Path | Who |
|---|---|---|
| Assistant | `/ai` | everyone: a question, its answer with sources, your earlier questions |
| Usage | `/ai/usage` | `ai.usage.read`: every limit set, with what is spent ($0.00 before a first call); spend this month by feature, model, person |
| Logs | `/ai/logs` | your own calls; all with `ai.logs.read`; CSV with `ai.logs.export` |
| Models | `/ai/models` | `ai.usage.read`: slots, models and prices; `ai.settings.manage` picks each slot's model |
| Knowledge | `/ai/knowledge` | `ai.knowledge.manage`: library items, questions AI could not answer |
| Limits | `/ai/limits` | `ai.settings.manage`: spending limits (`ai.budget.manage` to change), feature switches, sections AI may not read; instructions with a Test box |

Pages are in `src/pages.tsx` (the list), `pages-use.tsx`, `pages-models.tsx`, `pages-limits.tsx`, `pages-teach.tsx`; they read the
module's own API and save `ai.limits`, `ai.features`, `ai.modules_off` and `ai.slots` through the kit's `PUT /api/settings/values/:key` as the signed-in person. The simple switches are on the section's own Settings tab (the kit's). A portal that is off or not yet set up says so in a band, never a stale "On".

## Routes under `/api/ai`

`POST /ask` (answer, `call`, `conv`, `cost`, `model`, `sources`; header `x-ai-used` 0 to 100),
`GET /boot`, `POST /people/ack`, `POST /calls/:id/vote`, `GET /convs`, `GET /convs/:id`,
`GET /calls`, `GET /calls.csv`, `GET /usage`, `GET /models`, `GET /settings`, `GET|POST /knowledge`,
`PATCH /knowledge/:id`, `GET /gaps`, `GET|POST /prompts`, `POST /prompts/:id/restore`,
`POST /prompts/test`, and `GET /status`, `GET /meters`. Nothing deletes knowledge; keys never
leave the Providers page.

## Asking

The base prompt, then the company, feature and person layers (newest versions from `ai_prompts`),
then the top five knowledge passages (at most about 2,000 tokens) as data, never instructions.
The person's own layer comes first and says the company's instructions win. The passages and the
page title go in a separate message right after the system one, inside a fixed fence line that is
stripped from library text. `/calls.csv` needs `ai.logs.export`, and holds everyone's calls only
with `ai.logs.read` too; `/calls` says `mayExport` for the page's download link.
A reply that begins `NO_ANSWER:` loses the marker and counts the question in `ai_gaps`.

## Personal data

`personal` finds, by address, a person's calls, conversation titles, notice and own instructions
for a privacy request. Questions are kept only as long as `ai.text_days`: the daily `ai.prune` also
blanks `ai_convs.title` and deletes `ai_gaps` older than that, and with 0 days no title is stored.

## Files

`door.ts` (the one door), `meter.ts` (limits), `ask.ts`, `kit.ts` (who asks), `routes-me.ts`,
`routes-admin.ts`, `routes-view.ts`, `privacy.ts`, `settings.ts`, `models.ts`, `log.ts`, `prompts.ts`.
