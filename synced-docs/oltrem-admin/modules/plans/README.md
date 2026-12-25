# @oltrem/plans

What a company sells by the week, month or year, who is on it, its invoices and visits. An add-on, off on a new portal. `createPlans` takes the
database and, where those parts are on, Invoices, Field jobs and the CRM. Three capabilities on bit
plane 51: `plans.read` and `plans.edit` at a location, `plans.manage` (plans and prices) for the
company. Whatever touches an invoice also needs `invoices.make` there, also while Invoices is off.

| Part | What it is |
|---|---|
| Plan | A price per period, its tax, and how often a visit comes. A new price counts from the next invoice of everyone without a price of their own |
| Invoice | Made on its day by the job `plans.bills`, once: its row and the next day are written together, and its id is the invoice's (`planned` in [invoices](../invoices/README.md)). A draft, or emailed when that customer's plan says so; a change of a plan never emails, the job does. One that fails is tried each day of its period, at the price of now; later, or when no run came (Invoices off), a person makes or drops it |
| Visit | Listed 30 days before. A person plans it as a field job, marks it done or leaves it out; the next counts from the day it was due. Its job cancelled, it is due again |
| End | A last day: nothing falls after it, what was made stays. One let go on starts at its next round |
| Overview | One row a customer (`src/year.ts`), drawn in the browser |
| Elsewhere | Needs you, Money ahead, the search, a CRM record's panel, a privacy request |

Without Field jobs a visit is marked as done. Routes are under `/api/plans`, their shapes in
`src/types.ts`.
