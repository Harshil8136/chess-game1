# @oltrem/ai

The portal's own AI (round 16): questions, drafts and summaries through one door that every AI
call passes, inside spending limits that cannot be passed. An add-on, off at first. Plane 41,
errors `4701` to `4708`, its own database `AI_DB` with migrations from `0001` in
`migrations-ai/` (ledger `oltrem_ai_migrations`). Wire it with
`createAi({ index, bindings, config, openKey })`; other modules call `ai.door(env, waitUntil, input)`.

**Providers.** Cloudflare's Workers AI (the `AI` binding) is the default everywhere and needs no
key. Anthropic, OpenAI, Gemini, xAI, Mistral, Groq, DeepSeek, OpenRouter and Workers AI on
another account work only with a key the company adds in Providers → AI, sealed like every
credential; the key is opened inside the call and never logged or sent to the browser.

**Roads** (setting `ai.road`). A, the default: every call goes through AI Gateway (gateway
`ai.gateway_id`, `default` when empty; the deploy makes `<worker>-ai`), with prompts kept out of
the gateway's logs. C: Cloudflare's Unified Billing through the gateway, no provider key; not yet
checked on a live account.

**Limits.** Before every paid call the door reserves the worst case (input estimate plus the
slot's most output, plus 15%) on every limit that applies, in one D1 batch: the portal's day and
month, the person's day and month, the feature's day and the key's month. A trigger refuses a
hold past a cap, so the whole batch fails and nothing is held; the person is told which limit
stopped it. The answer settles the real cost; a hold with no answer is charged in full by the
hourly sweep. Defaults: portal US$1 a day and US$5 a month, a person US$0.50 a day, a feature
US$0.50 a day, a key nothing until set (`ai.limits`). Workers AI counts neurons against
Cloudflare's free 10,000 a day (cap 9,000); at a money cap the setting `ai.at_cap` falls back
to the free model or stops.

**Off by default.** Reading portal data (`ai.data_access`) and personal data
(`ai.personal_access`). The whole module (`ai.enabled`), each module (`ai.modules_off`), the
fleet (`ai.fleet_off`) and named models (`ai.blocked`) can be switched off. A person may make
6 calls a minute, the portal 60 (the `LIMIT_6` and `LIMITS` bindings).

**Records.** Each call is a row in `ai_calls` (who, feature, model, tokens, cost, outcome) and
an Analytics Engine point (`ai-call`); the text is kept gzipped in the bucket under `ai/text/`
for `ai.text_days` (30 by default, 0 keeps none), never for personal data unless allowed. Jobs
`ai.sweep` (hourly) and `ai.prune` (daily); health check `ai.database`. Until `AI_DB` answers,
every route answers `KIT-E-4701` (AI is being set up).

**Two databases.** Each portal uses 2 D1 databases. A free Cloudflare account holds 10, so 5
portals per account; the deploy refuses before changing anything on a full account. AI's own
database spreads the work, but daily reads and writes are shared across the account. The
nightly backup copies it beside the main one (`backup.ai_database_id`, written by the deploy).

Routes: `GET /api/ai/status`, `GET /api/ai/meters` (`ai.usage.read`), `POST /api/ai/ask`.
The pages, the panel and the features come in the next pushes (archive/records, round 16).
