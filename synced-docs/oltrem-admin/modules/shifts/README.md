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
`config` reads the setting `shifts.swaps_ask`: a planner says yes to a swap (on when left out).

It returns `store` and the manifest, stands on IAM, the audit log and the company's clock, and adds
one table and one setting. Two capabilities on bit plane 27, held at a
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
| Whoever works a published shift may offer it; it stays theirs until a colleague has it. Who worked there within 35 days, sees the schedule and is free is told (`told` 30) | Nobody is left without a person, nor mailed for nothing |
| One person asks; a planner answers, unless the setting is off or the asker plans there (`KIT-E-3705` once it is over). Other times or another person end the offer | A swap is seen before it is one |
| A failed email is reported and never undoes the change | The schedule stays right when mail is down |

## Pages and routes

| Path | Shows |
|---|---|
| `/shifts` | Planners: a week grid (seven day buttons on a phone), a hue a label, drafts dashed; a free cell reads "9 to 5 shop", empty means their usual; drag with Undo (`/ui/shifts.js`; every change is also a form), swaps to answer above it. Staff: own next shifts, and open and offered ones with **Take it** or **Ask for it**. No shift yet: a first week, drafted from the hours worked, shop hours, two turns or nothing |
| `/shifts/:id` | One shift; **Take it**, **Offer it**, **Give it back**, **Change it**, **Remove it** |

Routes, each with its words in `src/module.ts` and `src/swap-routes.ts`: `GET /shifts` (`view`
`VIEWS`, `week` any day in it; `listed` 500), `/shifts/:id`, `/week`, `/people` (200); `POST /shifts`
(`label` 100, `note` 500), `/shifts/:id` with `/remove`, `/take`, `/untake`, `/offer` (`offer` 200),
`/cover`, `/answer` and `/withdraw`, `/publish`, `/copy` and `/start`.

Module parts: Needs you (swaps to answer, drafts and open shifts in the next `ahead` 14 days where the person plans),
the privacy answer (every shift given to a person), and `store.calendar(env, session, from, to)`
(own published shifts, `calendar` 200, titled `Shift: <label>`, for `@oltrem/connect`'s calendar
link). Audited, refusals too: `shifts.plan`, `.change`, `.remove`, `.publish` and `.copy` (week and
count), `.take`, `.untake`, `.start`, `.offer`, `.cover`, `.answer`, `.withdraw`.

## Table and errors

Migration `0038`: `shifts_items` (place, person or none, start and end in UTC, label, note,
published, who planned it and when); `0223` adds the index for a week by start; `0280` the offer: since when, why, who asked.

Block `37xx`: `KIT-E-3701` busy then, `3702` cannot be taken (taken, a draft, or started), `3703` no
such person who is on, `3705` swap over.

Not built: one shift for another in one press; breaks and planned against clocked hours.

**Home figures (round 17 v2).** `home:` is `today`: the person's own published shifts that start today, by time, in the Today list.
