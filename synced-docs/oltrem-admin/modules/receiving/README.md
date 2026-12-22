# @oltrem/receiving

Supplier orders and goods received, with batch, expiry, certificate and inspection; needs the CRM
(a vendor is a Supplier). Plane 36, errors `45xx`, migrations `0156`, `0166`, `0171`.
Saved views, Filter. A failed item takes a report; `receiving.costs.edit` sees landed cost;
Scan fills boxes.
With Stock on, usable goods are in it (Stock README).

**Home figures (round 17 v2).** `home:` is `expected` (items ordered and not received, note "N past their day").
**Supplier bills** (`receiving.bills.edit`): a supplier's bill, its items matched to what came, its due day and payments.
Paying only records it; no money moves.
