# @oltrem/email

Email as the kit sends it (plan 8.1, 8.2). A message is asked for once, rendered
from a typed template and checked at once, so a mistake is the caller's answer and never a
failed send later. The outbox and the queue carry it to `deliver`, which sends it through the
tenant's active email instance from `@oltrem/providers` and, when that one refuses, through each
failover in order. The kit keeps its own lease per message key in D1, so a message the queue
brings twice is sent once. A key made of a person's words (an address, a file's name) is shaped
into a sound one, never refused. The company's sending domains and the
sender addresses on them live here too: who may send from which address, and whether a domain
is set up well enough for bulk mail; and the company's saved templates and lists, the designs
bulk mail is written with and the people it goes to.
Its AI guide and ready-made actions: `src/guide.ts`.
`POST /write` counts its people (`mails`), so an API key's mail limits hold it.
`bindings(env).core`: the kit's tables' database; `db`: email's (may be apart).

## Contents

This README is split by section, so each part can be read whole.

| Part | Sections |
|---|---|
| [using-it](docs/using-it.md) | Using it; settings; templates; sending, the lease and failover |
| [write](docs/write.md) | Write, the Email pages and the composer; what is kept |
| [write-2](docs/write-2.md) | Write's parts: templates and HTML; addresses, sending, files, Sent |
| [senders-and-sending-domains](docs/senders-and-sending-domains.md) | Senders and sending domains; the SPF limit; the simple provider card |
| [senders-and-sending-domains-2](docs/senders-and-sending-domains-2.md) | Delivery reports set up by API; the Addresses page |
| [saved-templates](docs/saved-templates.md) | Saved templates; Saved lists |
| [bulk-mails-pipe](docs/bulk-mails-pipe.md) | Bulk mail's pipe; the allowance; Ready to send |
| [email-settings](docs/email-settings.md) | The Email settings page: sections, the setup checklist, how an add-on adds a section |
| [routes](docs/routes.md) | Every route, by area; health, warm-up, tables, settings |
| [delivery-reports](docs/delivery-reports.md) | Delivery reports; do-not-mail; health; personal data |
| [tables-and-the-error-codes](docs/tables-and-the-error-codes.md) | The tables and the error codes |
