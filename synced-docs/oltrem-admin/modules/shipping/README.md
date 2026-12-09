# @oltrem/shipping

Packing slips and shipments for accepted quotes, whole or in parts, never more than is left:
ready, shipped (carrier, tracking, boxes, weight; the customer is emailed), delivered, cancelled.
The slip has no prices. Capabilities `shipping.read` and `shipping.edit` (plane 35); errors `44xx`;
one table (migration `0155`); needs Quotes; the CRM timeline is not told.

**Removing it.** Untick it under Settings, Modules, Add-ons. Quotes are untouched.
