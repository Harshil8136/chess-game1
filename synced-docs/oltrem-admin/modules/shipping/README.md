# @oltrem/shipping

Packing slips and shipments of accepted quotes; needs Quotes. Plane 35, errors `44xx`, migrations
`0155`, `0163`. Saved views, search and Filter on the list.
The slip uses Business details (`business` option): logo, address, tax numbers, prefix, footer, no
prices; `billTo` fills Ship to. Its email links a private PDF (`GET /hooks/shipping/pdf/:token`).
A line may carry a lot (`POST /shipments/:id/lots`). `GET /shipments/:id/certificate` (PDF, and
`/certificate/paper`) is a certificate of conformance; settings `shipping.certificate_statement`
and `shipping.certificate_signer`.

**Home figures (round 17 v2).** `home:` is `toship` (shipments ready to go out, at the places the person may view).
