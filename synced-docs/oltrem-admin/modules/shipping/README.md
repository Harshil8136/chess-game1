# @oltrem/shipping

Packing slips and shipments of accepted quotes; needs Quotes. Plane 35, errors `44xx`, migrations
`0155`, `0163`.
Saved views on the list.
The slip uses the standard paper of Business details (`/quotes/business`, from the `business` option): logo, address, tax numbers, Ship to, number prefix and footer, no prices. `billTo` fills Bill to from the CRM company.
The slip email links a private PDF (`GET /hooks/shipping/pdf/:token`, only its hash kept, as for quotes and invoices). The list has a search and a Filter (dates, customer).
