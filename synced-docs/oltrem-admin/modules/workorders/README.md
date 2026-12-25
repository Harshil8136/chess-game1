# @oltrem/workorders

What is made, at which step, by when, what it took. An add-on. Plane 54, by location: `workorders.read`, `workorders.run` (start, stop, finish), `workorders.manage` (make, change, cancel, areas, others' time).

| Part | What it is |
|---|---|
| Order | What, how many, for whom, by when; from a quote (as estimated), a line of it, or an earlier order |
| Step | Ready once the one before is done or begun; gets its good pieces |
| Area | Where steps are done. With its hours a week, Workload (`load.ts`, `plan.ts`) says what will be late and when a new one is ready |
| Run | Time and pieces on a step. Undone for 10 minutes; past 12 h it asks how long |
| Material | What it takes, in Stock by SKU or name: taken or put back at once |
| Outside | A step a supplier does (`outside.ts`): paper, day due back, cost |
| On time | `figures.ts`: late, scrap and why, time, suppliers |
| Check | What is measured at a step (`checks.ts`); one not right waits for who plans it. Its PDF: `report.ts` |
| Customer | A person emails the day, a new one, or that it is ready (`tell.ts`) |
| Elsewhere | A quote's, invoice's and shipment's page, Needs you, search, a customer, privacy, AI apps |

The last step finishes it; cancelling keeps what was made. Job profit has a quote's orders as one job.
