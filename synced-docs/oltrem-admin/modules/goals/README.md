# @oltrem/goals

Monthly targets on the figures the modules already report: invoices paid, new customers, overdue
invoices. A goal names one figure and a target in its unit (cents for money). Each shows the month
so far, its pace to the month's end (UTC days), and whether it is ahead, on track or behind. An
optional add-on, off on a new portal until the Vendor ticks it on the Parts page.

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

Stands on IAM, the audit log and the analytics module's `figures`. No binding, secret or variable.
Two capabilities on bit plane 45, at the company: `goals.read` and `goals.manage`. A figure to follow is
shown only to who may set goals and see the report it is in.

## How it works

| Part | What it is |
|---|---|
| Figures | `goals_figures` holds the latest value of every figure a module reports |
| Refresh | `POST /api/goals/refresh` reads every report; the job `goals.refresh` (every 6 hours, daily with no goal) only the modules live goals use, and every report once someone who sets goals opened the page a day after the last time (`oltrem_meta` `goals.full`). Both save the figures and today's point for each live goal, and drop points past 400 days |
| Pace | `value / day of month * days in month` for money, counts and bytes; a share or days as it is |
| State | Behind: pace under 90% of a target to reach, or over 110% of one to stay under (`good = 'down'`). Ahead: at or past it. Otherwise on track |
| Needs you | For who manages goals: each goal behind after day 10 of the month |
| Audit | `goals.create`, `.edit`, `.archive`, `.unarchive` |

With no goal yet the page offers up to six figures (`GET /first`), each with a target from last
month's pace. A goal draws two months, or six on request (`?past=1`). A figure's `before` is the same days a month ago.

Tables `goals`, `goals_figures` and `goals_points` come from `migrations/0198_goals.sql`.
