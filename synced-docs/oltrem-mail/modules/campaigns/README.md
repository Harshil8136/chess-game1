# @oltrem/campaigns

Bulk email: a message written in the portal, sent to a saved list, in chunks within a
daily limit the email provider's plan allows. Every message carries the one-click unsubscribe Gmail
and Yahoo ask of bulk senders (RFC 8058); addresses that unsubscribe, complain or bounce
are kept on the company's do-not-mail list (the email module's) and never mailed a
campaign again. A campaign sits at a place of the company; the roles held there decide who may
read, write and send it. It goes out from an email
module sender address on a domain that passes its check.

A campaign is a saved template or plain text, sent to a saved list by an engine that
loses nothing in silence: every five minutes it hands each due campaign's next people to the email
module's bulk pipe, within the plan, the day's limit and the campaign's pace. An answer
that never came is resent under its key or left to a person; three refusals in a row, or spam
and bounces past the providers' limits, pause it with an alert. A large send waits for an approver (the Owner's own yes if nobody else may). When done, the starter is emailed how it went.
An AI app's guide and actions are in `src/guide.ts`.
Starting a campaign counts the people waiting (`mails`), so an API key's limits hold it.

## Contents

This README is split by section, so each part reads whole.

| Part | Sections |
|---|---|
| [using-it](docs/using-it.md) | Using it; who may do what |
| [a-campaign-step-by-step](docs/a-campaign-step-by-step.md) | Writing a campaign; sending it |
| [cloudflare-plan](docs/cloudflare-plan.md) | The Cloudflare plan; leaving the list; the pages; search, reports, personal data |
| [routes](docs/routes.md) | Routes; health; the warm-up; tables; settings |
| [errors](docs/errors.md) | Errors; not built yet; tests |

## Sending limits

The Campaigns page ends with the day's room (`GET /room`), in three views of the same figures:
bars with a forecast (default), percent cards, and one status. The forecast is
today's pace against the daily limit; it names when the limit runs out, says so when too little
has gone out to tell a pace, and says the rest waits for midnight UTC at the limit.
`?limits=bars|cards|status` shows one; Keep this view stores it in a cookie for a year (no database row, no KV write).

**Consent and the gate (2026-12-20).** A campaign's people come only from a saved list; a pasted or
uploaded CSV inside a campaign is closed. Only people whose consent record allows marketing on the
send date get it (`email_consent`, the email module's), checked again before each send; the rest
are skipped as "no consent for marketing"; a campaign `topic` (1038) also skips who chose other topics. The footer is locked: the business name, mailing address
and a contact from the portal's `quotes.business_details` setting, then the optional
`campaigns.footer` line, then the unsubscribe link; its page links the preference page and withdraws or resumes consent. `gate.ts` is the pure
compliance check that Schedule and Send now run on the server; its hard items must pass. List-Unsubscribe
carries the link and a `mailto:` (sender's address, subject "unsubscribe"; Mail acts on DMARC pass).

**The list, the builder and the results (2026-12-21).** A slim list; a draft opens in a builder (autosave, Duplicate, A/B subject test); a sent one shows its results. Steps: [a campaign step by step](docs/a-campaign-step-by-step.md).
