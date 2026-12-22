# @oltrem/goals

Monthly targets on the figures the modules already report: invoices paid, new customers, overdue
invoices, and so on. A goal names one figure and a target in the figure's own unit (cents for
money, a plain number otherwise). Each goal shows the month so far, the pace to the month's end
(the month so far projected over the month's days, in UTC), and whether it is ahead, on track or
behind. An optional add-on, off on a new portal until the Vendor ticks it on the Parts page.

## Using it

```ts
const analytics = createAnalytics<Env>({ /* ... */ modules: () => modules });
const goals = createGoals<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  figures: analytics.figures,
});
const modules = [iam.module, /* ... */ withPages(goals.module, goalsPages)];
```

It returns `store` and the manifest and stands on IAM, the audit log and the analytics module's
`figures`. No binding, secret or variable. Two capabilities on bit plane 45, read at the company
itself: `goals.read` (see goals) and `goals.manage` (add, change, archive, refresh).

## How it works

| Part | What it is |
|---|---|
| Figures | `goals_figures` holds the latest value of every figure each module reports; the New goal dialog lists them |
| Refresh | `POST /api/goals/refresh` reads every report once; the job `goals.refresh` (every 6 hours) reads only the modules live goals use, nothing when there is no goal, and every report once a day. Both upsert the figures in one batch, write today's point for each live goal and drop points older than 400 days. A page view never reads `figures` |
| Pace | `value / day of month * days in month` for money, counts and bytes; a share or a number of days is read as it is |
| State | Behind: pace under 90% of a target to reach, or over 110% of one to stay under (`good = 'down'`). Ahead: at or past it. Otherwise on track |
| Needs you | For people who manage goals: one item for each goal that is behind, after day 10 of the month |
| Audit | `goals.create`, `goals.edit`, `goals.archive` and `goals.unarchive` |

With no goal yet the page offers up to six figures (`GET /first`; only last month is stored, so older months are read for one figure on request).

Tables `goals`, `goals_figures` and `goals_points` come from `migrations/0198_goals.sql`.
