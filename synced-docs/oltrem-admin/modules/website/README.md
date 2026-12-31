# @oltrem/website

Website content: staff keep what their website shows, press Publish, and the site shows it. The
website says what it has, so the kit knows nothing of any business. An optional add-on, off until
the portal switches it on. Stands on IAM, the audit log, the database and the files bucket.

## What the website provides

| It serves | What |
|---|---|
| `GET /content-model.json` | A `SiteModel` (`src/types.ts`): name, currency, `notify` and optional `starter` (paths), sections with their fields |
| `GET <starter>` | Starting content: `{ sections: { <id>: [values with a slug] } }`, 2 MB at most |
| `POST <notify>` | Told of a publish: `{"version":"..."}`, a Standard Webhooks signature keyed by the feed key's text; it may refuse with `{"error":"why"}` |

It reads `/hooks/website/feed/<key>` (`etag` is the version):
`{ version, currency, items: { <section>: [{ ...values, slug }] }, <single section>: { ...values } }`.
A picture's `src` is `/media/<id>`, fetched from `/hooks/website/pic/<id>`: only one that a published
item shows is handed out.

## Who may do what

Bit plane 57, for the whole company: `website.read`, `website.edit` (drafts, pictures, starting
content), `website.publish`, `website.connect` (the address, the feed address, a new key).

## The parts of an item

`data` is what people edit; the website's copy is beside it and changes only by a publish: an item is
new, changed, live or hidden (it leaves at the next publish, as a removed one does).

- A save is checked against the section's fields. A required field may be empty; such an item is
  left out of a publish, which says so.
- The slug comes from the title, unique in its section.
- Limits: 500 items a section, a 4 MB feed, 8 MB a picture (webp, jpeg, png or avif by its bytes).

Tables `website_*` (`migrations/0384_website.sql`); files under `website/<company>/`. One website a
company; no history of earlier values, no publishing at a set time.
