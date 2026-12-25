# @oltrem/workorders

What is being made, at which step, by when, and what it took. An add-on. Capabilities on bit plane 54, each at a location: `workorders.read`, `workorders.run` (start, stop, finish), `workorders.manage` (make, change, cancel, areas, others' time).

| Part | What it is |
|---|---|
| Order | What is made, how many, for whom, by when, from an accepted quote (as estimated), a line of it, or like an earlier order |
| Step | Ready once the one before is done or begun; given the good pieces of the last one done |
| Area | Where steps are done, named by the company; the floor is filtered by it. With its hours a week, Workload (`load.ts`, `plan.ts`) says what is ahead or likely late, and when a new one can be ready |
| Run | Someone's time and pieces on a step. Undone within ten minutes; past 12 hours it asks how long |
| Material | What all pieces take, found in Stock by SKU or name: what is short, taken or put back in one press |
| Check | What is measured at a step (`checks.ts`), typed a piece at a time at the bench; one not right waits for who plans the order. The customer's PDF is `report.ts` |
| Elsewhere | The job on a quote's, invoice's and shipment's page, Needs you (late orders), the search, a customer's record, a privacy request, AI apps |

The last step finishes the order; cancelling keeps what was made. Shapes: `src/types.ts`.
Job profit has a quote's orders as one job. Not yet: presses kept while offline.
