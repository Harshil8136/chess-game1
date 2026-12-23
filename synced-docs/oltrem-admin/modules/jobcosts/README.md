# @oltrem/jobcosts

What each project and field job earned: what was invoiced before tax, less supplier bills, expenses,
other costs and hours. An add-on, off on a new portal. `createJobCosts` takes the database and
`modules`, the parts that are on. Three capabilities on bit plane 50, held at the company; what an
hour of a person costs is pay data with its own, `jobcosts.rates`.

| Part | What it is |
|---|---|
| Other parts | Each part's `costing` ([core-module](../../packages/core-module/README.md)). One the person does not see at every place, or that fails, is named and not counted |
| By itself | A project's invoices by its deal, a field job's invoice, hours clocked or on site |
| By hand | A bill or expense, whole or split, never above its amount; another cost; hours |
| Hour costs | The first counts for all hours, a change from its month on |
| Privacy request | What an hour of the person costs, and hours typed for them |

The list ([kept.tsx](src/kept.tsx)) counts the cents kept over the finished jobs that have an invoice
and costs; the rest are named, not counted. Its three orders are in the address (`by=`).

Routes are under `/api/jobcosts`, their shapes in `src/types.ts`; the sums are in `src/sums.ts`.
