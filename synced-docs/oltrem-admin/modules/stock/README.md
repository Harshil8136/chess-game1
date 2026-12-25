# @oltrem/stock

Items on hand at a place, whose roles decide who sees and changes them. A
quantity changes only by a move (in, out, a count, a transfer), and every move is kept. At its reorder
point an item waits in Needs you. An add-on, off on a new portal.

## Using it

`createStock({ index, bindings })` returns `store` and the manifest. Two capabilities on bit plane 43, read at the item's place: `stock.read` (see
items and moves, search) and `stock.edit` (add, change, move, archive).

A cut list says so under the table (`more`). With no item yet, who may add gets a table to type or
paste into (`GET /start`, `POST /rows`: up to 50, all or none, twice adds once), Products or a CSV. `GET`/`PATCH /cells`: on hand by SKU, for a grid elsewhere.

## An item

| Part | What it is |
|---|---|
| Name, SKU, code, unit, note | `sku` is unique at its location; `code` is the maker's, read at `/code` |
| Quantity | On hand and reorder point, plain numbers with up to three decimals (kept in thousandths), at most 1,000,000,000 |
| Place | Chosen when the item is added; it stays there |
| Cost of one | In the portal's currency, to a thousandth of a cent; only who changes the item sees it. What Receiving last paid is offered in a press. A move out keeps it, so a job is charged what it cost that day (`spent.ts`) |
| State | Out (none on hand), Low (at or below a reorder point above 0), or fine |
| Archived | Out of the list and search until restored; it refuses moves and edits |

A move is `in`, `out` (refused below zero) or `count`, written with the quantity in one batch. A new
item's quantity is its first move.

## Transfers and counts

A **transfer** takes some of an item to another location, into its item there with the same SKU
(without one, the same name), or a new one with no reorder point. It needs `stock.edit` at both, writes an out and an in move (read as Transferred
to or from) in one batch, and refuses more than is on hand or a match that is archived.

A **count** sets what is on hand to what was found; a match is kept as "Checked".

## Pages and routes

| Path | Shows |
|---|---|
| `/stock` | What to order (`order.ts`: six weeks of the last eight weeks' use less what is on hand, never under the mark; under 21 days known, twice the mark; plus what open work orders take) to change, copy, print, or order in Receiving (by email without it); what is on the way is not asked for again; each item's level, use by week, last day and **Change**; tabs Low, Moves, Archived; a search; **New item** |
| `/stock?view=count` | **Count**: a location's items one at a time with large keys (`stock.js`), kept in the browser until the end lists what differs and saves it (`POST /counts`, 200 at once); what moved meanwhile is asked for again |
| `/stock/:id` | Its facts; a form to record In or Out with a note; **Transfer** and **Count** in dialogs; its recent moves; **Edit**, **Archive** (confirmed); an archived item's warning band with Restore it |

Routes are under `/api/stock` (`src/module.ts` lists them, `src/types.ts` their shapes): reading needs
`stock.read`, every write `stock.edit` at the item's place, a transfer at both. Caps: `scanned` 1,000 items, `found` 100, `moves` 50, `used` 2,000.

Needs you lists the items at or below their reorder point, not on the way, for who changes stock there; search finds names and SKUs. Every change is audited; `stock.low` once when an item falls to its
reorder point, for automations.

## Tables and errors

`stock_items` and `stock_moves` (before, after, by whom, from which source), in thousandths. A SKU in use is `KIT-E-0409`.

## From Receiving and Shipping

`follow` (`stock-links.ts`, while Stock is on) moves the item there whose SKU, else name, is the part: receipts in while usable (held or failed goods come out), shipments out
(never below zero; what ran short shows on the item and in Needs you until counted), a cancelled
shipment back. So do a work order's material and a finished field job's parts. Another unit (pcs and each are one) is reported, not moved.
A move's source makes it happen once; `intent` keeps the follow in the outbox with the write itself.
