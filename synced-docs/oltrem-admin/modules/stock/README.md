# @oltrem/stock

What the company keeps on hand: ingredients, supplies, parts, goods. Each item sits at a place whose
roles decide who sees and who changes it, with a unit, a SKU and a reorder point. The quantity
changes only by a move (stock in, stock out, a count or a transfer), and every move is kept, so the history
always adds up. When an item reaches its reorder point it waits in Needs you for the people who
restock it. An optional add-on, off on a new portal until the Vendor ticks it on the Parts page.

## Using it

```ts
const stock = createStock<Env>({ index: iam.index, bindings: (env) => ({ db: env.DB }) });
const modules = [iam.module, /* ... */ withPages(stock.module, stockPages)];
```

It returns `store` and the manifest and stands on IAM and the audit log. No binding, secret,
variable or job. Two capabilities on bit plane 43, read at the item's place: `stock.read` (see
items and moves, search) and `stock.edit` (add, change, move, archive).

A cut list says so under the table (`more`).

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
guarded by the same test, so a change made meanwhile cannot take the quantity below zero. The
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
| `/stock` | A line of numbers (items, low, out of stock); chips All, Low, Archived; a search of names and SKUs; **New item** in a dialog; a table with the item, SKU, on hand, reorder point, location and a Low or Out word |
| `/stock/:id` | Its facts; a form to record In or Out with a note; **Transfer** and **Count** in dialogs; its recent moves; **Edit**, **Archive** (confirmed); an archived item's warning band with Restore it |

| Route | Needs | What it does |
|---|---|---|
| `GET /items` (`view` all, low or archived; `q`) | `stock.read` | `scanned` (1,000) by name, or `found` (100) for a search; with the totals |
| `POST /items` | `stock.edit` at the place | Adds one, with the quantity on hand now |
| `GET /items/:id` | `stock.read` at its place | One, with its latest `moves` (50) |
| `PATCH /items/:id` | `stock.edit` at its place | Name, SKU, unit, reorder point, note; a SKU in use at the location is 409 |
| `POST /items/:id/move` | `stock.edit` at its place | `kind`, `qty`, `note`; answers `onHand` |
| `POST /items/:id/transfer` | `stock.edit` at both places | `toScopeId`, `qty`, `note`; answers `toItemId` |
| `POST /items/:id/count` | `stock.edit` at its place | `counted`, `note`; answers `onHand` |
| `POST /items/:id/archive` | `stock.edit` at its place | `archived` true or false |

Module parts: Needs you (the items at or below their reorder point, for people who change stock at
their place) and search (names and SKUs where readable). Audited, refusals too: `stock.create`,
`.edit`, `.move`, `.transfer`, `.count`, `.archive`, `.unarchive`; `stock.low` once when an item
falls to its reorder point, for automations.

## Tables and errors

Migrations `0196`, `0220`, `0225` and `0232`: `stock_items` (place, name, SKU, unit, on hand and reorder point in thousandths,
note, made, changed, archived) and `stock_moves` (each move: kind, quantity, what was on hand before and after,
note, by whom, when, source). A SKU in use is `KIT-E-0409`.

Not built: purchase orders and suppliers; costs and values; barcodes.

## From Receiving and Shipping

`follow` (client's `stock-links.ts`, only while Stock is on) moves the item at that place whose SKU,
else name, is the part: receipts in while usable (held or failed goods come out), shipments out
(never below zero; what ran short shows on the item and in Needs you until counted), a cancelled
shipment back. Another unit (pcs and each are one) is reported, not moved.
A move's source makes it happen once; `intent` keeps the follow in the outbox with the receipt's or
shipment's own write, so a request cut off after it is made good. A shipment sent before 22 Dec 2026
gives nothing back when cancelled.

## Tests

`test/stock.test.ts`: items, SKUs, moves with decimals, below zero refused, archive, low list,
Needs you, search, access, audit, `follow`,
transfers and counts.
