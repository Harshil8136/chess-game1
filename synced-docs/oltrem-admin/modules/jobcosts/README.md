# @oltrem/jobcosts

What each project, field job and work order earned: what was invoiced before tax, less bills,
expenses, other costs and hours. An add-on, off on a new portal. Three capabilities on bit plane 50, held at the company; what an
hour of a person costs is pay data with its own, `jobcosts.rates`.

| Part | What it is |
|---|---|
| Other parts | Each part's `costing` ([core-module](../../packages/core-module/README.md)). One the person does not see at every place, or that fails, is named and not counted |
| By itself | A project's invoices by its deal, a field job's one, a work order's by its quote; hours clocked, on site or on steps; a work order's material at its cost in Stock |
| By hand | A bill or expense, whole or split, never above its amount; another cost; hours |
| Hour costs | The first counts for all hours, a change from its month on |
| Privacy request | What an hour of the person costs, and hours typed for them |

The list ([kept.tsx](src/kept.tsx)), the latest 60 of all parts or of one, counts the cents kept over the finished jobs that have an invoice
and costs; the rest are named. An invoice two listed jobs have counts once (`also`).

Routes are under `/api/jobcosts`, their shapes in `src/types.ts`; the sums are in `src/sums.ts`.
