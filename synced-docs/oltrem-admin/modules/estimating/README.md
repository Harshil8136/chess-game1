# @oltrem/estimating

What a job costs, and the price to ask. An add-on, off at first.
Bit plane 55, each at a location: `estimating.read`, `estimating.edit`, `estimating.rates.edit` (the rates and what a new estimate starts with).

| Part | What it is |
|---|---|
| Rate | An hour of work, a material (waste, sold by the sheet) or outside work |
| Estimate | Its lines priced for up to five quantities: set-up once, the rest a piece, then profit and a least price |
| Price | `src/sums.ts` alone (the page's script uses it too) |
| Quote | A draft through Quotes' own route, as the person; a work order from it takes over steps, times and material |
| What it took | Time and material planned beside real, the profit made; after three jobs over 10% off, that pace |
| Last paid | A material's cost in Receiving, to who may see it there, when over 2% off |
| Drawing | A flat DXF's size and cut (`src/dxf.ts`), read in the browser: never sent or kept |

The customer never sees a cost. Routes: `/api/estimating`; shapes: `src/types.ts`.
