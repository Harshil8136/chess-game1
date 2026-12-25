# @oltrem/assets

The company's equipment (laptops, keys, tools, vans) at each place, who holds which since when, and
when its service is due. An item is handed on, given back or taken back, each undone in one press;
every move is kept. What people whose account is off still hold shows in Needs you, with the email
that asks for it.

## Using it

```ts
const assets = createAssets<Env>({
  bindings: (env) => ({ db: env.DB }),
  send: (env, m) => sendMail(env, ASSET_MESSAGE.id, m), // to, subject, text, key
});
const modules = [iam.module, /* ... */ withPages(assets.module, assetsPages)];
```

`send` tells a person of the company; `mail` emails any address
(without it nobody is asked back); `outbox` holds the news until Undo has passed.

Two capabilities on bit plane 24, read at the item's place: `assets.view` and `assets.manage` (add,
edit, hand on, take back, retire). Whoever holds an item sees and returns it (`assets.self`).

## An item

Limits are `LIMITS` in `src/assets.ts`.

| Part | What it is |
|---|---|
| Name, tag, code, notes | `name` (200); `tag` (100), one item per tag in the company or none (`KIT-E-3401`); `code`, read at `/code`; `notes` (2,000) |
| Holder | A person of the company, since when and `due` back (late: Needs you) |
| Retired | When, with the reason in its moves; it no longer moves |
| Moves | `MOVES`: given (to whom, `note` 500), returned, retired (why); the newest `moves` (50) shown |
| Service | `services` (20): what, how often, next due. Done moves it a round on. Needs you a week before (`ahead`) |

Handed only to a person of the company who is on, or the person signed in. It changes hands only from
the holder the page showed, so two moves at once give one. Retired only when nobody holds it.

## Pages and routes

| Path | Shows |
|---|---|
| `/assets` | A row a person with their things, whoever left first, then the shelf; press or drag a thing to hand it on; with nothing yet, or `?add=many`, a box to type them in |
| `/assets/things`, `/retired`, `/yours` | Everything; what was retired; the reader's own |
| `/assets/labels` | A label a thing with a QR code to its page (`?id=` one, `?find=`), 48 a page, to print |
| `/assets/service` | What is due, the soonest first, each done in one press |
| `/assets/:id` | Who had it as a line in time, its history and service |

| Route | Needs | What it does |
|---|---|---|
| `GET /items` (`view` `VIEWS`, `find`) | `assets.self` | `listed` (200) from `scanned` (1,000), with places and counts |
| `POST /items`, `/items/many` | `assets.manage` at the place | Adds one, or `added` (100) with who has each |
| `GET /items/:id`, `/codes?code=` | `assets.self`, holder or viewer | One with its moves; what a label names |
| `PATCH /items/:id`; `POST …/give`, `/retire` | `assets.manage` at its place | Changes it; hands it on; retires it |
| `POST /items/:id/return` | `assets.self`, holder or manager | Back on the shelf |
| `GET /service`; `POST …/service/:service/done`, `/undo` | `assets.self`, holder or manager | What is due; records it |
| `POST …/service`, `PATCH …/:service`, `/stop` | `assets.manage` | Sets a service |
| `POST /undo` | `assets.self` | The person's own last move, `UNDO_SECONDS` (25) |
| `POST /ask` | `assets.manage` | Emails somebody who left |
| `GET /people`, `/places` | `assets.manage`, `assets.view` | Who it may go to; where it is kept |

## Tables and errors

`0034`, `0347`: `assets_items` and `assets_moves`; `0368`: `assets_service`, `assets_serviced`.

Block `34xx`: `KIT-E-3401` the tag names another item, `3402` not a person of the company who is on,
`3403` it can no longer change that way.

Not built: photos, signatures at hand-over; value.

## Tests

Each file under `test/` opens with what it covers.
