# @oltrem/receiving

Supplier orders and goods received; needs the CRM (a vendor is a company of type Supplier). Plane 36, errors `45xx`, migrations `0156`, `0166`, `0171`, `0235`, `0270`, `0272`, `0275`, `0362`, `0365`.
With Stock on, usable goods are in it. A supplier's email offers its new day (`asked.ts`).

**On the way**: what one supplier sends under one number, for one day and place, is one delivery. Checked in with one press, up to 25 lines;
a line changed meanwhile stays on the way. What is missing stays a line with no day, unless
`more` is false; what is broken is an item of its own, failed, with its picture. Undo:
one's own, 5 minutes, while nothing changed. The slip (JPEG, PNG) is kept once with all that came
in; `/receiving/in` finds the order of one that waits (`PUT /slips/waiting`, 7 days, 20 a person). What was ordered already goes in
one a line (`POST /orders`, 100 at most). A supplier new to the CRM is added there.
**Arrived**, **Not right** (held, failed or reported): filtered lists. Page read: `model.ts`.
`receiving.costs.edit` sees landed cost; Scan fills boxes.

`receiving.steps`: an automation orders an item again, as last time. A press is heard once
(`receiving.create`, `receiving.receive`); `targets` names each item in.

**An order to a supplier** (`/receiving/order`, `/api/receiving/purchases`, `purchase.ts`): what runs low in
Stock or a work order is short of (`asked=`), one part a supplier (who sent it last), prices from `lastPaid` for who sees costs. It takes the next
`PO-` number and its lines are on the way at once. A person sends it: an email with a link to its PDF
(`/hooks/receiving/order/…`, 30 days), or says it was ordered another way. It can change until something
came, as a revision to send again.

**Supplier bills** (`receiving.bills.edit`): items matched to what came, its due day, and payments, only recorded.
`lastPaid` gives Estimating what a unit last cost. **Prices** (`/receiving/prices`, `receiving.costs.edit`,
`prices.ts`): what each item cost over a year, and who was cheaper.
