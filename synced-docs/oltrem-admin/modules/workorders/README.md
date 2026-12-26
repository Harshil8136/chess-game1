# @oltrem/workorders

What is made, and how far it is. An add-on. Plane 54, by location: `workorders.read`, `workorders.run` (start, stop, finish), `workorders.manage` (the rest).

| Part | What it is |
|---|---|
| Order | What, how many, for whom, by when; from a quote (as estimated), a line of it, an earlier order, or said in a line. Accepted quotes with none: `sold.ts` |
| Step | Ready once the one before is done or begun; gets its good pieces |
| Area | Where steps are done; a step named as one starts there. With its week's hours, Workload (`load.ts`, `plan.ts`) says what is late and when a new one is ready |
| Run | Time and pieces on a step. Undo: 10 minutes; past 12 h it asks |
| Material | What it takes, in Stock by SKU or name: taken or put back at once. What is on its way; the rest ordered in one press |
| Outside | A supplier's step (`outside.ts`): paper, day due back, cost |
| On time | `figures.ts`: late, scrap and why, time, suppliers |
| Check | What is measured at a step (`checks.ts`); one not right waits for who plans it. Its PDF: `report.ts` |
| Customer | Emailed the day, a new one, or that it is ready (`tell.ts`) |

The last step finishes it; cancelling keeps what was made. Job profit has a quote's orders as one job.
