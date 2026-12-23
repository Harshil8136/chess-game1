# @oltrem/shipping

Packing slips and shipments of accepted quotes; needs Quotes. Plane 35, errors `44xx`, migrations
`0155`, `0163`, `0238`, `0302` (`arrives_on`, told to the customer). The list goes by next step (`by=next`), with the accepted quotes still to ship
(`GET /ready`). A shipment keeps where it goes (else the CRM's `billTo`); its tracking
link comes from the number (`src/carriers.ts`).
The slip uses Business details (`business` option) and the Papers page's texts (`0292`), no prices, and says what is to come. Its email links a private PDF (`GET /hooks/shipping/pdf/:token`).
A line may carry a lot (`POST /shipments/:id/lots`). `GET /shipments/:id/certificate` (PDF) is a
certificate of conformance; settings `shipping.certificate_statement`, `shipping.certificate_signer`.
With Stock on, shipping moves it (Stock README). Home's `toship` counts what is ready.

**Parcels follow themselves.** `shipping.follow` (`src/follow.ts`, `0320`) asks the connected
tracking service about each shipped one with a number, for 60 days at most: the last scan shows on
its page, one that arrived is marked delivered (nobody is emailed), a stuck one is in Needs you.
