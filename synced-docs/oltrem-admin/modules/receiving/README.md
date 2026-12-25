# @oltrem/receiving

Supplier orders and goods received; needs the CRM (a vendor is a company of type Supplier). Plane 36, errors `45xx`, migrations `0156`, `0166`, `0171`, `0235`, `0270`, `0272`, `0275`.
With Stock on, usable goods are in it. A supplier's email offers its new day (`asked.ts`).

**On the way** (round 42): lines ordered from one supplier, under one number, for one day and place
are one delivery. Checked in with one press, up to 25 lines: each on its own stamp, so a line changed
meanwhile stays on the way alone. What is missing stays a line with no day, unless
`more` is false; what is broken is an item of its own, failed and reported, with its picture. Undo:
one's own, 5 minutes, while nothing changed. The slip (JPEG, PNG) is kept once with all that came
in; `/receiving/in` finds the order of one that waits (`PUT /slips/waiting`, 7 days, 20 a person). Orders go in
one a line (`POST /orders`, 100 at most), the amount before or after the thing. A supplier new to the CRM is added there, here and on
a bill, by whoever may change customers. A letter about it is written, never sent.
**Arrived**, **Not right** (held, failed or reported): lists with saved views and Filter.
`receiving.costs.edit` sees landed cost; Scan fills boxes.

`receiving.steps`: an automation orders an item again, as last time. A press is heard once
(`receiving.create`, `receiving.receive`), as "Hinge and 4 more"; `targets` names each item in.

Home's `expected`: items not received yet, and how many are past their day.
**Supplier bills** (`receiving.bills.edit`): a supplier's bill, its items matched to what came, its due day and payments.
Paying only records it; no money moves. A supplier not found is added from the bill (CRM rights apply).
`lastPaid` gives Estimating what a unit last cost.
