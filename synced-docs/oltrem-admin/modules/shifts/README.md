# @oltrem/shifts

Who works when at each place. A planner drafts a week, each shift with a person or left open, and
publishes it: everyone on it is emailed their shifts. People see their own on the phone and take
open ones. `@oltrem/timeclock` records the hours worked.

## Using it

```ts
const shifts = createShifts<Env>({
  bindings: (env) => ({ db: env.DB }),
  timeZone: async (env) => (await settingsFor(env)).get<string>(TIME_ZONE_SETTING.key), // kept in UTC
  send: async (env, message) => {
    await email.send(env, {
      tenantId: message.tenantId,
      template: 'shifts.message',
      to: [{ email: message.to }],
      data: { subject: message.subject, text: message.text },
      messageKey: message.key,
    });
  },
  // A published week's messages leave from the queue, one person an event (`shifts.message`).
  queue: async (env, events) => {
    await env.EVENTS.sendBatch(events.map((body) => ({ body })));
  },
});
const modules = [iam.module, /* ... */ withPages(shifts.module, shiftsPages)];
```

Optional `away`, `holidays` and `worked` read its neighbours; without them the grid draws less.

It returns `store` and the manifest, stands on IAM, the audit log and the company's clock, and adds
one table, no binding, secret, variable or setting. Two capabilities on bit plane 27, held at a
place: `shifts.view` (the published schedule, taking open shifts) and `shifts.plan` (plan, change,
remove, publish, drafts included). Everyone sees their own published shifts.

## The rules

| Rule | Why |
|---|---|
| A draft is seen only by its place's planners until the week is published there | People see a schedule once decided |
| A day and two times on the company's clock; an end before the start is the next day | A night shift is typed as said; daylight saving is the clock's |
| One shift at a time a person, checked in the statement that writes it (`KIT-E-3701`) | Two planners cannot double-book someone |
| Given to a person of the company who is on, by address (`KIT-E-3703`), or left open | Nobody is put on a shift they cannot see |
| An open published shift not yet started is taken once, by someone who sees the place and is free (`KIT-E-3702`) | The first to take it has it, with no clash |
| Publishing emails each person their week's shifts there, from the queue (without `queue`, in the request, which a large week outgrows); a change emails who works it now and who no longer does; removal emails who worked it | Nobody learns of a change by surprise |
| **Copy last week** makes drafts at the same clock times, leaving out one that exists or whose person is busy or off, in one statement | One tap, across daylight saving; copying twice does nothing |
| Planning over approved time off needs `anyway` (`KIT-E-3704`); why is never shown | A yes, not a slip |
| Who took a shift may give it back until it starts, by the audit log | An undo, not a swap |
| A failed email is reported and never undoes the change | The schedule stays right when mail is down |

## Pages and routes

| Path | Shows |
|---|---|
| `/shifts` | Planners: a week grid (seven day buttons on a phone), a hue a label, drafts dashed; a free cell reads "9 to 5 shop", empty means their usual; drag with Undo (`/ui/shifts.js`; every change is also a form). Staff: own next shifts and open ones with **Take it**. No shift yet: a first week, drafted from the hours worked, shop hours, two turns or nothing |
| `/shifts/:id` | One shift; **Take it**, **Give it back**, **Change it**, **Remove it** |

| Route | Needs | What it does |
|---|---|---|
| `GET /shifts` (`view` `VIEWS`, `week`) | everyone | A week (`week` any day in it): `mine` (own and takeable) or `schedule` (`listed` 500), with drafts waiting and `draftPlaces`; past `listed`, `more`, and the page says so |
| `POST /shifts` | `shifts.plan` at the place | A draft: place, day, two times, an address or none, a label (`label` 100) and note (`note` 500) |
| `GET /week` (`week`) | everyone | What the page draws |
| `POST /start` | `shifts.plan` at the place | Drafts a first week |
| `POST /shifts/:id/untake` | `shifts.view` at its place | Gives a taken shift back |
| `GET /people` | `shifts.plan` somewhere | The company's people who are on, the reader first, `people` (200) |
| `GET /shifts/:id` | everyone | To who works it, sees its place once published, or plans it |
| `POST /shifts/:id`, `/remove` | `shifts.plan` at its place | Change times, person, label, note; remove |
| `POST /shifts/:id/take` | `shifts.view` at its place | Take an open shift |
| `POST /publish` | `shifts.plan` at the place | Publishes the week's drafts and emails each person; `published` is how many |
| `POST /copy` | `shifts.plan` at the place | Copies the week before as drafts, saying how many were copied and left out |

Module parts: Needs you (drafts and open shifts in the next `ahead` 14 days where the person plans),
the privacy answer (every shift given to a person), and `store.calendar(env, session, from, to)`
(own published shifts, `calendar` 200, titled `Shift: <label>`, for `@oltrem/connect`'s calendar
link). Audited, refusals too: `shifts.plan`, `.change`, `.remove`, `.publish` and `.copy` (week and
count), `.take`, `.untake`, `.start`.

## Table and errors

Migration `0038`: `shifts_items` (place, person or none, start and end in UTC, label, note,
published, who planned it and when); `0223` adds the index for a week by start.

Block `37xx`: `KIT-E-3701` busy then, `3702` cannot be taken (taken, a draft, or started), `3703` no
such person who is on.

Not built: swaps; breaks and planned against clocked hours.

**Home figures (round 17 v2).** `home:` is `today`: the person's own published shifts that start today, by time, in the Today list.
