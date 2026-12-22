# @oltrem/assets

The company's equipment (laptops, phones, keys, tools) at each place, and who holds which since when.
An item is handed on, given back or taken back, each undone in one press; it is retired once nobody
holds it, saying why. Every move is kept. What people whose account is off still hold shows in Needs
you and on top of the page, with the email that asks for it.

## Using it

```ts
const assets = createAssets<Env>({
  bindings: (env) => ({ db: env.DB }),
  send: async (env, m) => {
    await email.send(env, {
      tenantId: m.tenantId,
      template: ASSET_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    });
  },
});
const modules = [iam.module, /* ... */ withPages(assets.module, assetsPages)];
```

It returns `store` and the manifest and stands on IAM and the audit log. `send` tells a person of the
company; `mail` emails any address (without it nobody is asked back); `outbox` holds the news until
Undo has passed. No binding, secret, variable or setting.

Two capabilities on bit plane 24, read at the item's place: `assets.view` and `assets.manage` (add,
edit, hand on, take back, retire). Whoever holds an item sees it and gives it back (`assets.self`,
every account).

## An item

Limits are `LIMITS` in `src/assets.ts`.

| Part | What it is |
|---|---|
| Name, tag, notes | `name` (200, as Laptop 14"); `tag` (100), one item per tag in the company or none (`KIT-E-3401`); `notes` (2,000) |
| Holder | A person of the company and since when; none when available |
| Retired | When, with the reason in its moves; it no longer moves |
| Moves | `MOVES`: added, given (to whom, `note` 500), returned, retired (why), with who and when; the newest `moves` (50) shown |

Handed only to a person of the company who is on, or the person signed in, the Vendor included
(`KIT-E-3402`, linking People to invite). Handing it on records returned and given. It changes hands
only from the holder the page showed, so two moves at once give one (`KIT-E-3403`). Retired only when
nobody holds it.

## Pages and routes

| Path | Shows |
|---|---|
| `/assets` | A row a person with their things, whoever left first, then the shelf; press or drag a thing to hand it on; with nothing yet, or `?add=many`, a box read one thing a line (core-ui `readThings`) |
| `/assets/things`, `/retired`, `/yours` | Everything in a list; what was retired; the reader's own, to give back |
| `/assets/:id` | Who had it as a line in time, its moves, Edit, Hand on, Take back, Retire |

| Route | Needs | What it does |
|---|---|---|
| `GET /items` (`view` `VIEWS`, `find`) | `assets.self` | `listed` (200) from `scanned` (1,000), with places and counts |
| `POST /items`, `/items/many` | `assets.manage` at the place | Adds one, or `added` (100) with who has each |
| `GET /items/:id` | `assets.self`, holder or viewer | One with its moves |
| `PATCH /items/:id`; `POST …/give`, `/retire` | `assets.manage` at its place | Changes it; hands it on; retires it |
| `POST /items/:id/return` | `assets.self`, holder or manager | Back on the shelf |
| `POST /undo` | `assets.self` | The person's own last move, `UNDO_SECONDS` (25) |
| `POST /ask` | `assets.manage` | Emails somebody who left |
| `GET /people`, `/places` | `assets.manage`, `assets.view` | Who it may go to; where it is kept |

Module parts: search, Needs you, the leaving list and the privacy answer. Audited, refusals too.

## Tables and errors

Migration `0034`: `assets_items` (place, name, tag, notes, holder and since, retired) and
`assets_moves` (item, move, person, who, when, note), a table of their own since each item's page
reads them and the audit log is not read by item.

Block `34xx`: `KIT-E-3401` the tag names another item, `3402` not a person of the company who is on,
`3403` it can no longer change that way. Bad input or retiring without a reason is `KIT-E-0422`, no
capability `KIT-E-0403`.

Not built: photos and signatures at hand-over; value and purchase date; reminders to give back.

## Tests

| File | Covers |
|---|---|
| `test/assets.test.ts` | Who may do and see what; one item per tag; moves, undo, the news and the emails; many at once; search; privacy |
| `test/pages.test.ts` | Who has what; the first day; the line in time; Undo; refusals that link their fix |

The client template's screens journeys walk both.
