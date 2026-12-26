# @oltrem/estimating

What a job costs, and the price to ask. An add-on, off at first.
Bit plane 55, each at a location: `estimating.read`, `.edit`, `.rates.edit` (also what a new one starts with).

| Part | What it is |
|---|---|
| Rate | An hour of work, a material (waste, sold by the sheet) or outside work |
| Estimate | Can start from a typed line. Its lines priced for up to five quantities: set-up once, the rest a piece, then profit and a least price |
| Price | `src/sums.ts` alone (the script too) |
| Asked | A website form's answer (`prices`, `src/asked.ts`) waits until priced, once for each part; `asked` keeps `form/answer` |
| Quote | A draft in Quotes, as the person; its work order takes over steps, times and material |
| What it took | Time, material and profit beside the plan; after 3 jobs a pace 10% off, and won against lost |
| Last paid | A material's cost in Receiving, to who sees it there, when 2% off |
| Drawing | DXF (`src/dxf.ts`, not sent) or cuts (`src/cuts.ts`), sheet or bar (`src/fit.ts`) |

The customer never sees a cost. Routes: `/api/estimating`; shapes: `src/types.ts`.
