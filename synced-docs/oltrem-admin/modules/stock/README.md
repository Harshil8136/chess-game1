# @oltrem/stock

What the company keeps on hand. Each item sits at a place whose
roles decide who sees and who changes it, with a unit, a SKU and a reorder point. The quantity
changes only by a move (stock in, stock out, a count or a transfer), and every move is kept. When an item reaches its reorder point it waits in Needs you for the people who
restock it. An add-on, off on a new portal.

## Using it

`createStock({ index, bindings })` returns `store` and the manifest. Two capabilities on bit plane 43, read at the item's place: `stock.read` (see
items and moves, search) and `stock.edit` (add, change, move, archive).

A cut list says so under the table (`more`). With no item yet, who may add gets a table to type or
paste into (`GET /start`, `POST /rows`: up to 50, all or none, twice adds once), Products or a CSV. `GET`/`PATCH /cells`: on hand by SKU, for a grid elsewhere.

## An item

Limits are `LIMITS` in `src/base.ts`.

| Part | What it is |
|---|---|
| Name, SKU, unit, note | `name` (200), `sku` (60, unique at its location when not empty), `unit` (20), `note` (500) |
| Quantity | On hand and reorder point, plain numbers with up to three decimals (kept in thousandths), at most 1,000,000,000 |
| Place | Chosen when the item is added; it stays there (stock moves, the item does not) |
| State | Out (none on hand), Low (at or below a reorder point above 0), or fine |
| Archived | Out of the list and search until restored; it refuses moves and edits |

A move is `in` (adds), `out` (subtracts; refused when it would go below zero, with nothing written)
or `count` (sets what is on hand). The new quantity and its move row are written in one batch, each
guarded by the same test. The
starting quantity of a new item is recorded as its first move.

## Transfers and counts

A **transfer** takes some of an item to another location, into its item there with the same SKU
(else, with no SKU, the same name; case does not matter), or a new one with the same name, SKU and
unit (no reorder point). It needs `stock.edit` at both, writes an out and an in move (read as Transferred
to or from) in one batch, and refuses more than is on hand or a match that is archived.

A **count** sets what is on hand to what was found, keeping what was there before, so the move
shows the difference; a count that matches is kept as "Checked". The item shows the day it was last
counted.

## Pages and routes

| Path | Shows |
|---|---|
| `/stock` | What to order (`order.ts`: six weeks of the last eight weeks' use less what is on hand, never under the mark; under 21 days known, twice the mark) to change, copy, print or email, saving nothing; each item's level, use by week, last day and **Change**; tabs Low, Moves, Archived; a search; **New item** |
| `/stock?view=count` | **Count**: a location's items one at a time with large keys (`stock.js`), kept in the browser until the end lists what differs and saves it (`POST /counts`, 200 at once); what moved meanwhile is asked for again |
| `/stock/:id` | Its facts; a form to record In or Out with a note; **Transfer** and **Count** in dialogs; its recent moves; **Edit**, **Archive** (confirmed); an archived item's warning band with Restore it |

Routes are under `/api/stock` (`src/module.ts` lists them, `src/types.ts` their shapes): reading needs
`stock.read`, every write `stock.edit` at the item's place, a transfer at both. The list reads
`scanned` (1,000) by name, or `found` (100) for a search; an item shows its latest `moves` (50),
and use is read from the newest `used` (2,000).

Module parts: Needs you (the items at or below their reorder point, for people who change stock at
their place) and search (names and SKUs where readable). Audited, refusals too: `stock.create`,
`.edit`, `.move`, `.transfer`, `.count`, `.archive`, `.unarchive`; `stock.low` once when an item
falls to its reorder point, for automations.

## Tables and errors

`stock_items` and `stock_moves` (what was on hand before and after, by whom, from which source), in
thousandths. A SKU in use is `KIT-E-0409`.

Not built: purchase orders; costs and values; barcodes.

## From Receiving and Shipping

`follow` (client's `stock-links.ts`, only while Stock is on) moves the item at that place whose SKU,
else name, is the part: receipts in while usable (held or failed goods come out), shipments out
(never below zero; what ran short shows on the item and in Needs you until counted), a cancelled
shipment back. Another unit (pcs and each are one) is reported, not moved.
A move's source makes it happen once; `intent` keeps the follow in the outbox with the receipt's or
shipment's own write, so a request cut off after it is made good. A shipment sent before 22 Dec 2026
gives nothing back when cancelled.
