# @oltrem/core-errors

Every error the kit can raise, defined once with a stable code, and the one shape every error
takes on the wire: an RFC 9457 problem document.
Plan sections 4.2 and 15.4.

## What an error is

```ts
import { defineErrors, KitError } from '@oltrem/core-errors';

export const BOOKING_ERRORS = defineErrors('booking', {
  FULL: {
    code: 'KIT-E-3001',
    status: 409,
    title: 'No room',
    meaning: 'Every place of that size is taken for part of the stay.',
    action: 'Offer other dates or a larger place.',
  },
});

throw new KitError(BOOKING_ERRORS.FULL, { detail: '12 to 14 June: no medium place' });
```

`invalid`, `forbidden`, `notFound`: the core's 422, 403, 404.

| Field | What it is for |
|---|---|
| `code` | `KIT-E-` and four digits, unique across the kit |
| `status` | the HTTP status, 400 to 599 |
| `title` | one to four words, sentence case, the standard term for the status unless one says more |
| `meaning` | one present-tense sentence, with exact nouns |
| `action` | one imperative sentence |
| `retry` | `never`, `safe`, `once`, `after-signin`, `after-reload`, `after-fix` or `after-wait` |
| `fix` | `grant-cap`, `reauth`, `retry`, `reload`, `edit-fields` or `none` |

Left out, `retry` and `fix` follow the status (401 after-signin and reauth, 403 never and
grant-cap, 409 after-reload and reload, 400 and 422 after-fix and edit-fields, 429 after-wait,
503 safe, other 5xx once, else never and none); a definition may override either. `defineErrors` checks each definition at load, so a duplicate code, a bad status or a
missing sentence fails the build. `lookupError` and `listErrors` return the resolved values.

## Code blocks

| Range | Owner |
|---|---|
| `0400` to `0599` | `core`: the HTTP shapes (`0401`, `0403`, `0404`, `0409`, `0422`, `0429`, `0440`, `0500`, `0503`) |
| `1001` to `1099` | `core`: module definition faults |
| `1100` to `1199` | the audit log |
| `1200` to `1299` | the outbox |
| `2000` and up | the modules, one block each, claimed in the module's README |

## The problem document

`problemResponse(error, { requestId, docsBase })` turns anything thrown into one response:

```json
{
  "type": "/docs/errors/KIT-E-0422",
  "title": "Invalid input",
  "status": 422,
  "detail": "name: too short",
  "instance": "1f3a…",
  "code": "KIT-E-0422",
  "action": "Correct the highlighted fields and submit again.",
  "errors": [{ "path": "name", "message": "too short" }]
}
```

`instance` is the request id. Content type `application/problem+json`, no-store. An error that is not a `KitError` becomes `KIT-E-0500`: its message never reaches the
client. The screens package serves every definition as one cached file, `/ui/errors.<v>.json`,
named in `data-errors` on each page.
