# @oltrem/automations

The portal acts on its own: one trigger and a flow of steps; every time it acts is a run.

## Using it

```ts
const automations = createAutomations<Env>({
  bindings: (env) => ({ db: env.DB, jobs: env.JOBS }),
  actions: [
    emailAction(email, ALERT_NOTICE.id), // and alertAction, taskAction, announceAction,
    chatAction(connections, chatApps), // webhookAction
    ...approvals.steps, // steps that change a record, offered by their module
    // a client's own: defineAction({ id, title, summary, fields, check?, run })
  ],
  timeZone: clock, // the company's (UTC when left out)
  kek: (env) => env.KEK, // seals each webhook URL and signing secret
});
const modules = [iam.module, /* ... */ withPages(automations.module, automationsPages)];
```

It reaches email, alerts, tasks and announcements only through the actions handed in. `bindings` may hand in `jobs` (the one Workflow). Bit plane 15, at the company:
`automations.read`, `.manage` (publish, switch; fresh sign-in), and split from it
`.edit`, `.test.run`, `.run` (fresh sign-in), `.runs.read`.

## An automation

| Part | What it is |
|---|---|
| When something happens | Audited actions that went through, chips by plain names (`src/events.ts`; only parts this portal has); `events` (20). One optional condition: a value equals a text, any case |
| On a schedule | Hourly, daily or weekly on the company's clock; a skipped, repeated or missed time runs once |
| Another app calls it | `/hooks/automations/<token>` (hashed, sealed under the KEK), an optional Standard Webhooks, Stripe, GitHub or Shopify signature; the body (64 KB) is `details`; once per sender id; 202 |
| Then (version 0) | One action; text may name `{{target}}`, `{{actor}}`, `{{at}}`, `{{type}}`, `{{automation}}`, `{{details.<name>}}` |
| Switched on | Only when ready (`KIT-E-2702` names what is missing); restarts the failure count and the schedule |
| Run now | On the newest matching row of the last 300, or a stand-in; a schedule as if due |

| Action | Fields | What it does |
|---|---|---|
| `email` | To (up to 20; a value gives one address, never one AI gave), Subject, Message | One email per address under the run's key, never sent twice |
| `alert` | Title, How serious, Detail | A second run while it is open counts on it |
| `task` | What, Assigned to, Due in days (0–365), Notes | To someone who may see tasks at the company, told by email |
| `announce` | Title, What it says, Each person confirms, Shown for days (1–365) | On everyone's Home |
| `chat`, `webhook` | Channel or Send to, Message | Through a developer connection that is on ; never filled from data |
| `web.read` | Web address, Which part | Reads data from a public https address, no key sent; values only after its `?`; a Test reads it too |

## Flows of steps

A flow (`src/flow.ts`) is a tree of steps: the actions handed in, `if`, `paths`, `loop` (200 items),
`wait` (a span or a date, business days, quiet hours), `waitfor` (an audited action, with a time to
give up), `stop`, `note`, and `ai` (below). A step retries, skips, stops or takes an error path.
`FLOW_LIMITS`: 60 steps, 6 levels, 10 paths, 900 Workflow steps a run.

Values are `{{path | formatter}}` over `event`, `record`, `automation`, `company`, `sN`, `item`,
`error` (`src/expr.ts`, no eval); the builder shows each by name, `[Customer’s name, first word]`. `record` is what the event is about: the `facts` its module gives,
read anew by each step that names it. Publishing asks for its own read permission,
and so do an event's details past its name and place, or a webhook step (`audit.read` where no part covers
the event). `*`, and a recorded action no part covers and no list offers, ask it always.

A draft is saved whole (64 KB, `ifMatch`). Publishing, making one or switching it on checks it (`lint`,
and that the person holds each action's `capability`) and writes a version that never changes; Restore
makes an old one the draft. A practice run sends and changes nothing and skips waits.

A flow with no wait, loop or AI and at most 24 action calls (tries counted) runs in the tick; any
other in the Workflow (`automations.flow`), each action keyed `<run key>.<step>`. After a wait, a run
switched off or deleted stops. The tick wakes runs waiting for an audited action (on its target or one of its `targets`), 10 a tick, from its
own place (`automations.wake`, held at a failed send), while any run is under way, also of a version published over. Run by hand, one goes on though it is off. The daily prune ends as Failed 10
left behind. Five failed runs in a row switch it off
(`pausedReason`) and raise an alert. One made before flows is version 0.
An alert an automation raised starts none (`alerts.raise`), so two cannot set each other off.

## Steps that change a record

A module offers its own as `steps` (`RecordStep`, `@oltrem/iam`), such as `approvals.ask` or `crm.deal`.
`listStep` makes one that only reads: `invoices.list`, `quotes.list`, `tasks.list` (500 read, 50 named). The builder
draws each from its `look`, fills in `start` and `from`, and offers what it `gives` to later steps.

- It acts as the person who published the version, with the rights they have at that moment (`actAs`).
  Without the right, the step fails with their name; once they cannot sign in, every step does.
- Its record's id comes from the run's key, so a step tried again makes no second.
- The audit row names the automation (`details.automation`) and the ids that led to it (`chain`): its own
  changes never set it off, and one in the chain, or a fourth in a row, is skipped and says so. What it
  wrote is marked `outside`: a form may have filled it, and Ask AI then asks before each change.
- `waitfor` with `approvals.answer` goes on at a yes or a no; `{{sN.data.answer}}` is `yes` or `no`.

## How it runs

`automations.run`, every 5 minutes while one is on, reads `readPerTick` (100) audit
rows after `oltrem_meta` `automations.seq` (refused rows and its own set nothing off), runs each
match, `runsPerTick` (20) a tick, the last hour's runs counted once per automation (one that does not fit waits), then the due schedules (next
time written first). With none on it moves to the log's end and sleeps (`'idle'`, 6 h); switching
one on wakes it. With schedules only, it sleeps to the next (6 h at most). Past `perHour` (60), or 500 a day (an alert too), one skipped run says so; the rest writes nothing (`src/caps.ts`). Each run is a row of `automations_runs` and the system's `automations.run` audit row; runs past 30 days go to the log archive (`RUN_LOG`).

## Pages and routes

| Path | Shows |
|---|---|
| `GET /ready?use=&with=` | The ready-made ones a connected service can do (`templates-apps.ts`), each switched on through that connection by `POST /ready/:id` as an automation of its own |
| `/automations` | Cards, Table or Board, each with its state, step map and last run; with none yet, the ready-made ones |
| `/automations/new` | **Sets** by what they do (`src/sets.ts`): read, tick, switch on together; or one by kind of work (`src/templates.ts`), with its runs in 30 days had it been on; one that writes to you asks the address |
| `/automations/attention` | Failed in 7 days, waiting over 30, switched off, each with its next step |
| `/automations/:id` | The builder, what is missing, who may change it, 50 runs; the webhook URL for a manager |

| Route | Needs | What it does |
|---|---|---|
| `GET /actions`, `/automations`, `/automations/:id` | `automations.read` | The actions; automations; one with its runs (`?about=1`: what each was about, for who may read it) |
| `GET /automations/:id/flow`, `/find?q=`, `/automations/:id/export` | read | Builder's view; find by name or steps; the flow as a file |
| `GET /using?connection=` | read | The automations with a step through one connection, and what that step is given |
| `GET /starts` | read | What the reader may do; each event's count on the last 30 days |
| `GET /attention`, `GET /todo` | runs.read | What needs a person; Home's to-do |
| `POST /drafts`, `PUT /automations/:id/draft`, `POST /automations/:id/copy` | edit | A new draft; save it (if `editors` names people: them or a manager); a copy |
| `POST /plan`, `POST /plan/check`, `GET /kit` | edit (`/plan` and AI) | Below |
| `POST /built` | edit; `on: true` manage | Below |
| `POST /automations/:id/test` | test.run | A practice run |
| `.../publish`, `.../restore/:version` | manage | Publish (`ifMatch`, the draft time as opened, refuses one saved since); restore |
| `POST /automations`, `PATCH /automations/:id` (and `editors`), `DELETE /automations/:id`, `POST /automations/:id/address`, `GET /people` | `automations.manage` | Make, change, delete, a new webhook URL; people to name |
| `POST /automations/:id/run`, `.../runs/:run/replay` | `automations.run`, and what each step needs | Run now; a failed run again under the first one's key (steps that worked are not redone), or a call again |
| Hook `POST /hooks/automations/:token` | the token (and signature) | 202; duplicate 200; 401, 404, 409 off, 413, 429 |

Audited:
`automations.create`, `.update` (fields, never values), `.delete`, `.run-now`, `.publish`,
`.restore`, the system's `automations.run`. Health `automations.runs` warns on a failing one.

## Tables and errors

`automations` (the webhook URL and signature sealed), `automations_versions`, and `automations_runs`:
each run's version, path (`s1:o,s2:b1`), sender id and what came in (16 KB, gone with the run).

Errors `2700`–`2799`, in `src/errors.ts`.

## AI step and helpers

`createAutomations({ ai })` takes `automationAi({ call, available })` (`src/ai.ts`), one call to the AI
add-on's door. With AI or the `automations` feature off, the builder says why and publishing refuses;
publishing one needs `ai.assistant.run`. The step has a `job` (`sort`, `extract`: JSON, the
quick model; `summarise`, `draft`: the writer), a `prompt`, optional `text` and `schema`, and gives
`{{s1.text}}`, `{{s1.data.label}}`, `{{s1.cost}}`. A practice run uses Workers AI. A refusal fails the
step, with no retry. In the builder: `POST /ai/describe` (drafted as `/plan` is, never saved), `/automations/:id/ai/explain`, `/suggest`.

## Built from a request

Ask AI's card and connected AI apps build one in three calls; the first two save nothing.

- `POST /plan` (`ask`, `said`, `from`) drafts it (`ai-flow.ts`), from the ready-made one closest (`nearest.ts`), and mends its form (`tidy.ts`: what follows `approvals.ask` waits for the yes). A rule on a state the record never has is asked again, then left open (`left-out.ts`). No start fits: the log's own (`recorded.ts`), then it asks.
- `POST /plan/check` looks at any flow, no AI: `says` (a sentence a step, `says.ts`), `questions`, `missing` (a service, right, setting or part), `issues`, whom it `reaches`; with `practise`, each email word for word.
- `POST /built` checks again and refuses while anything is missing. `on: 'ask'` files `automations.publish` in Approvals (`asked.ts`): a yes publishes the draft that was read, as who says it; one changed since is refused.

An address, link or channel that `said`, `answers` and the records do not hold is taken out and asked for (`settle.ts`), with any value the record lacks (`left-out.ts`). So is a first check nobody asked for (`narrows.ts`: `s1.only`, `every` takes it out). An answer goes by its question's id: `s2.to`, `s3.for`, `s5.b1.0`, `s2.text.link`, `start.schedule` (`day 08:30`).
