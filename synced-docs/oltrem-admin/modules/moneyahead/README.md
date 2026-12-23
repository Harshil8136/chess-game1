# @oltrem/moneyahead

The next eight weeks of money: what is in the bank, what comes in and goes out, and the first day it
would run short. An add-on, off on a new portal. `createMoneyAhead` takes the database and `modules`,
the parts that are on. Two capabilities on bit plane 48, held at the company.

| Part | What it is |
|---|---|
| Balance | Typed by a person, one a currency. Needs you stops trusting it after 30 days |
| Payments | Rent, pay and others, once or every week, 2 weeks, month, 3 or 6 months, or year; 100 at most |
| Other parts | Each part's `ahead` ([core-module](../../packages/core-module/README.md)), read as the person looking. One they cannot see at every place, or that fails, is named |
| Bank file | A CSV of the account, read by `src/bank-file.ts` (a head or none, English, French or Spanish) and not kept; its lines are, each once however often a file is added. `src/match.ts` offers what each may be: a part's `bank`, or a payment above. A person presses, the part records the payment under its own right, Undo takes both back |
| Sums | `src/weeks.ts`, day by day; currencies are never added together. Late invoices are in no week |
| The line | `src/line-view.tsx` and `/ui/moneyline.js`: a step a day, invoices as pins to drag, up to four "what if"s and the ways out of a day under zero. Worked out in the browser: a try sends and saves nothing. The weeks stand in its place on paper, without scripts and with no balance |

Routes are under `/api/moneyahead`, their shapes in `src/types.ts`.
