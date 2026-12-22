# @oltrem/automations

The portal acts on its own: one trigger and a flow of steps; every time it acts is a run.

## Using it

```ts
const automations = createAutomations<Env>({
  bindings: (env) => ({ db: env.DB, jobs: env.JOBS }),
  actions: [
    emailAction(email, ALERT_NOTICE.id), // a template with a subject and a text
    alertAction(alerts),
    taskAction(tasks.store),
    announceAction(announcements.store),
    chatAction(connections, chatApps), // Slack, Teams, Discord, Google Chat
    webhookAction(connections, hookApps), // Zapier, Make, n8n, any URL
    ...approvals.steps, // steps that change a record, offered by their module
    // a client's own: defineAction({ id, title, summary, fields, check?, run })
  ],
  timeZone: async (env) => 'America/Mexico_City', // the company's clock (UTC when left out)
  kek: (env) => env.KEK, // seals each webhook URL and signing secret
});
const modules = [iam.module, /* ... */ withPages(automations.module, automationsPages)];
```

It returns `store` and the manifest, and reaches email, alerts, tasks and announcements only
through the actions handed in. `bindings` may hand in `jobs` (the one Workflow). Bit plane 15, at the company:
`automations.read`, `.manage` (publish, switch; fresh sign-in), and split from it (2026-12-20)
`.edit`, `.test.run`, `.run` (fresh sign-in), `.runs.read`.

## An automation

Limits are `LIMITS` in `src/automations.ts`.

| Part | What it is |
|---|---|
| When something happens | Audited actions that went through, chips by plain names (`src/events.ts`; only parts this portal has); `events` (20): `forms.answer`, `files.*`, `*`. One optional condition: a value equals a text, any case |
| On a schedule | Hourly, daily or weekly on the company's clock; a skipped time runs an hour later, a repeated one once; a time missed while down runs once |
| Another app calls it | `/hooks/automations/<token>` (hashed, sealed under the KEK), an optional Standard Webhooks, Stripe, GitHub or Shopify signature; the body (64 KB) is `details`; once per sender id; 202 |
| Then (version 0) | One action; text may name `{{target}}`, `{{actor}}`, `{{at}}`, `{{type}}`, `{{automation}}`, `{{details.<name>}}` |
| Switched on | Only when ready (`KIT-E-2702` names what is missing); restarts the failure count and the schedule |
| Run now | On the newest matching row of the last 300, or a stand-in; a schedule as if due |

| Action | Fields | What it does |
|---|---|---|
| `email` | To (up to 20), Subject, Message | One email per address under the run's key, never sent twice |
| `alert` | Title, How serious, Detail | Under `automations.<automation>`, so a second run while open counts on it |
| `task` | What, Assigned to, Due in days (0–365), Notes | At the company, to someone who may see tasks there, told by email; once per run |
| `announce` | Title, What it says, Each person confirms, Shown for days (1–365) | At the company, on Home; the run's key its id. On a schedule, a reminder that comes back |
| `chat`, `webhook` | Channel or Send to, Message | Through a developer connection that is on (Slack and the like, Zapier, Make, n8n, any URL), once per run key; never filled from data |

`defineAction` fields are `text`, `textarea`, `emails`, `choice` or `connection`; `run` returns the
run's note, and throws to fail.

## Flows of steps

A flow (`src/flow.ts`) is a tree of steps: the actions handed in, `if`, `paths`, `loop` (200 items),
`wait` (a span or a date, business days, quiet hours), `waitfor` (an audited action, with a time to
give up), `stop`, `note`, and `ai` (below). A step retries, skips, stops or takes an error path.
`FLOW_LIMITS`: 60 steps, 6 levels, 10 paths, 900 Workflow steps a run.

Values are `{{path | formatter}}` over `event`, `record`, `automation`, `company`, `sN`, `item`,
`error` (`src/expr.ts`, no eval). `record` is what the event is about: the `facts` its module gives,
read anew by each step that names it. Publishing asks for its own read permission.

A draft is saved whole (64 KB, `ifMatch`). Publishing, making one or switching it on checks it (`lint`,
and that the person holds each action's `capability`) and writes a version that never changes; Restore
makes an old one the draft. A practice run sends and changes nothing and skips waits.

A flow with no wait, loop or AI and at most 24 action calls (tries counted) runs in the tick; any
other in the Workflow (`automations.flow`), each action keyed `<run key>.<step>`. After a wait, a run
switched off or deleted stops. The tick wakes runs waiting for an audited action (on its target or one of its `targets`), 10 a tick, from its
own place (`automations.wake`, held at a failed send). A run that cannot finish ends Failed: the daily
prune closes 10 left behind. Five failed runs in a row switch it off
(`pausedReason`) and raise an alert. One made before flows is version 0.

## Steps that change a record

A module offers its own (`RecordStep`, `@oltrem/iam`): `approvals.ask`, `receiving.order`,
`crm.deal`, `crm.deal-stage`, `invoices.of-quote`. The portal lists them in `actions`; the builder
draws each from its `look`, fills in `start` and `from`, and offers what it `gives` to later steps.

- It acts as the person who published the version, with the rights they have at that moment (`actAs`).
  Without the right, the step fails with their name.
- Its record's id comes from the run's key, so a step tried again makes no second.
- The audit row names the automation (`details.automation`); its own changes never set it off. What it
  wrote is marked `outside`: a form may have filled it, and Ask AI then asks before each change.
- `waitfor` with `approvals.answer` goes on at a yes or a no; `{{sN.data.answer}}` is `yes` or `no`.

## How it runs

`automations.run` (`RUN_JOB`), every 5 minutes while one is on, reads `readPerTick` (100) audit
rows after `oltrem_meta` `automations.seq` (refused rows and its own set nothing off), runs each
match, `runsPerTick` (20) a tick, the last hour's runs counted once per automation (a row that does not fit waits whole), then the due schedules (next
time written first). With none on it moves to the log's end and sleeps (`'idle'`, 1 h); switching
one on wakes it. Past `perHour` (60) one skipped run says so; the rest of the hour writes nothing. Each run is a row of `automations_runs` and the system's `automations.run` audit row; `automations.prune` removes runs past 30 days.

## Pages and routes

| Path | Shows |
|---|---|
| `/automations` | Cards, Table or Board, each with its state, step map and last run; with none yet, the ready-made ones; up to six, more to switch on |
| `/automations/new` | Ready-made ones by kind of work (`src/templates.ts`), each with how often it would have run in 30 days; **Switch it on** makes, publishes and starts it in one press. Someone who may only look sees who to ask |
| `/automations/attention` | Failed in 7 days, waiting over 30, switched off, each with its next step |
| `/automations/:id` | The builder, what is missing, who may change it, 50 runs |

| Route | Needs | What it does |
|---|---|---|
| `GET /actions`, `/automations`, `/automations/:id` | `automations.read` | The actions; automations; one with its runs |
| `GET /automations/:id/flow`, `/find?q=`, `/automations/:id/export` | read | Builder's view; find by name or steps; the flow as a file |
| `GET /starts` | read | What the reader may do; each event's count on the last 30 days |
| `GET /attention`, `GET /todo` | runs.read | What needs a person; Home's to-do |
| `POST /drafts`, `PUT /automations/:id/draft`, `POST /automations/:id/copy` | edit | A new draft; save it (if `editors` names people: them or a manager); a copy |
| `POST /automations/:id/test` | test.run | A practice run |
| `.../publish`, `.../restore/:version` | manage | Publish; restore |
| `POST /automations`, `PATCH /automations/:id` (and `editors`), `DELETE /automations/:id`, `POST /automations/:id/address`, `GET /people` | `automations.manage` | Make, change, delete, a new webhook URL; people to name |
| `POST /automations/:id/run`, `.../runs/:run/replay` | `automations.run` | Run now; a failed run again under its own key (steps that worked are not redone), or a call again |
| Hook `POST /hooks/automations/:token` | the token (and signature) | 202; duplicate 200; 401, 404, 409 off, 413, 429 |

Parts: search, Home's to-do, privacy search, Reports' Services section. Audited:
`automations.create`, `.update` (fields, never values), `.delete`, `.run-now`, `.publish`,
`.restore`, the system's `automations.run`. Health `automations.runs` warns on a failing one.

## Tables and errors

`0023`: `automations` and `automations_runs`. `0110`: the webhook URL and signature, sealed; a
run's sender id and what came in (16 KB, gone with the run). `0192`: drafts, `automations_versions`,
each run's version and path (`s1:o,s2:b1`).

Block `2700`–`2799`: `2701` no such action, `2702` not ready to switch on, `2703` `max` (50) reached,
`2704` no KEK (503), `2705` draft moved, `2706` steps to fix.

## AI step and helpers

`createAutomations({ ai })` takes `automationAi({ call, available })` (`src/ai.ts`), one call to the AI
add-on's door. With AI or the `automations` feature off, the builder says why and publishing refuses;
publishing one needs `ai.assistant.run`. The step has a `job` (`sort` and `extract` answer JSON on the
quick model; `summarise` and `draft` use the writer), a `prompt`, optional `text` and `schema`, and gives
`{{s1.text}}`, `{{s1.data.label}}`, `{{s1.cost}}`. A practice run uses Workers AI. A refusal fails the
step with the door's words, with no retry. In the builder, with `automations.edit`: Describe it
(`POST /ai/describe`, must pass `lint`, never saved), Explain and Suggest improvements
(`POST /automations/:id/ai/explain`, `/suggest`).

## Tests

Each file under `test/` opens with what it covers.
