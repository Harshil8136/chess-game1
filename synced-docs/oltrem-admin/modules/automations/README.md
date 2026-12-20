# @oltrem/automations

The portal acts on its own, when something happens or on a schedule ("when a website form is
answered, email the sales team"): one trigger and a flow of steps; every time it acts is a run.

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
| When something happens | Audited actions that went through, chips by plain names; `events` (20): `forms.answer`, `files.*`, `*`. One optional condition: a value equals a text, any case |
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

`defineAction` fields are `text`, `textarea`, `emails`, `choice` (with options) or `connection`; `run` gets the
env, company, automation, event, filled values and a run key, returns the run's note, and throws to
fail.

## Flows of steps (2026-12-20)

A flow (`src/flow.ts`) is a tree of steps: the actions handed in, `if`, `paths`, `loop` (200 items),
`wait` (a span or a date, business days, quiet hours), `waitfor` (an audited action, with a time to
give up), `stop`, `note`; `ai` and the portal-change kinds show as coming soon and block publishing.
Values are `{{path | formatter}}` over `event`, `automation`, `company`, `sN`, `item`, `error`
(`src/expr.ts`, no eval). A step retries, skips, stops or takes an error path. `FLOW_LIMITS`: 60
steps, 6 levels, 10 paths, 900 Workflow steps a run.

A draft is saved whole (64 KB, `ifMatch`, `KIT-E-2705`); publishing checks it (`lint`, `KIT-E-2706`)
and writes a version that never changes; Restore makes an old one the draft; a practice run sends
nothing and skips waits. A flow with no wait, loop or AI runs in the tick; any other starts
`automations.flow` in the Workflow, where neighbouring quick steps share one step and each action is
keyed `<run key>.<step>`. The tick wakes a run waiting for an audited action. Five failed runs in a
row switch it off (`pausedReason`). One made before has version 0 and runs its action as before.

## How it runs

`automations.run` (`RUN_JOB`), every 5 minutes while one is on, reads `readPerTick` (100) audit
rows after `oltrem_meta` `automations.seq` (refused rows and its own set nothing off), runs each
match, `runsPerTick` (20) a tick (a row that does not fit waits whole), then the due schedules (next
time written first). With none on it moves to the log's end and sleeps (`'idle'`, 1 h); switching
one on wakes it. Past `perHour` (60) a run is skipped. Each run is a row of `automations_runs` and
the system's `automations.run` in the audit log; `automations.prune` removes runs past 30 days.

## Pages and routes

| Path | Shows |
|---|---|
| `/automations` | Chips All, On, Off, Failing; each with state, trigger, action, last run; **New automation** |
| `/automations/new` | **When** and **Then** cards (apps with their logos), then **Details**; **Continue with Slack** when a chat app has no channel |
| `/automations/:id` | State, trigger, what is missing; **Run now**, **Switch on** or off, **Delete**; **Webhook URL**; the form; the newest 50 runs with **Received data** and **Replay** |

| Route | Needs | What it does |
|---|---|---|
| `GET /actions`, `GET /automations`, `GET /automations/:id` | `automations.read` | The actions and fields; the automations; one with what it needs and its runs; each with `timeZone` |
| `GET /automations/:id/flow` | read | The builder's view |
| `POST /drafts`, `PUT /automations/:id/draft` | edit | A new draft; save it |
| `POST /automations/:id/test` | test.run | A practice run |
| `POST /automations/:id/publish`, `.../restore/:version` | manage | Publish; restore |
| `POST /automations` (`name`, `trigger` event, schedule or hook, `events`, `schedule` or `verify`, `condition`, `action`, `input`, `on`), `PATCH /automations/:id`, `DELETE /automations/:id`, `POST /automations/:id/address` | `automations.manage` | Make, change, delete, a new webhook URL |
| `POST /automations/:id/run`, `POST /automations/:id/runs/:run/replay` | `automations.run` | Run now; replay a call |
| Hook `POST /hooks/automations/:token` | the token (and signature) | 202; duplicate 200; 401, 404, 409 off, 413, 429 |

Parts: search, the privacy search (what other apps sent), Reports' Services section. Audited:
`automations.create`, `.update` (fields, never values), `.delete`, `.run-now`, `.publish`,
`.restore`, the system's `automations.run`. Health `automations.runs` warns on a failing one.

## Tables and errors

`0023`: `automations` and `automations_runs`. `0110`: the webhook URL and signature, sealed; a
run's sender id and what came in (16 KB, gone with the run). `0192`: drafts, `automations_versions`,
each run's version and path (`s1:o,s2:b1`).

Block `2700`–`2799`: `KIT-E-2701` an action the portal does not have, `2702` not ready to switch
on, `2703` the company has `max` (50), `2704` no KEK to seal a webhook URL (503), `2705` draft moved,
`2706` steps to fix.

Not built yet: steps that change the company's data (a service identity each); AI steps.

## Tests

Each file under `test/` opens with what it covers; the client template's screens test makes one
from the pages.
