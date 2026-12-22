# @oltrem/campaigns

Bulk email: a message written in the portal, sent to a saved list, in chunks within a
daily limit the email provider's plan allows. Every message carries the one-click unsubscribe Gmail
and Yahoo ask of bulk senders (RFC 8058); addresses that unsubscribe, complain or bounce
are kept on the company's do-not-mail list (the email module's) and never mailed a
campaign again. A campaign sits at a place of the company; the roles held there decide who may
read, write and send it, from a sender on a domain that passes its check.

A campaign is a saved template or plain text, sent to a saved list by an engine that
loses nothing in silence: every five minutes it hands each due campaign's next people to the email
module's bulk pipe, within the plan, the day's limit and the campaign's pace. An answer
that never came is resent under its key or left to a person; three refusals in a row, or spam
and bounces past the providers' limits, pause it with an alert. A large send waits for an approver (the Owner's own yes if nobody else may). When done, the starter is emailed how it went.
An AI app's guide is in `src/guide.ts`.
Starting a campaign counts the people waiting (`mails`), so an API key's limits hold it.

## Contents

| Part | Sections |
|---|---|
| [using-it](docs/using-it.md) | Using it; who may do what |
| [a-campaign-step-by-step](docs/a-campaign-step-by-step.md) | Writing a campaign; sending it |
| [cloudflare-plan](docs/cloudflare-plan.md) | The Cloudflare plan; leaving the list; the pages; search, reports, personal data |
| [routes](docs/routes.md) | Routes; health; the warm-up; tables; settings |
| [errors](docs/errors.md) | Errors; not built yet; tests |

## Sending limits

The Campaigns page ends with the day's room (`GET /room`), as bars with a forecast, percent cards
or one status (`?limits=bars|cards|status`, kept in a cookie).

**Consent and the gate (2026-12-20).** A campaign's people come only from a saved list
(or a form, below). Only people whose consent record (`email_consent`) allows marketing on the
send date get it, checked again before each send; the rest are skipped as "no consent for marketing"; a campaign `topic` (1038) also skips who chose other topics. The footer is locked: business name, mailing address
and a contact from `quotes.business_details` (or Invoices', or `campaigns.business_*`), then the optional
`campaigns.footer` line, then the unsubscribe link; its page links the preference page and withdraws or resumes consent. `gate.ts` is the
check Schedule and Send now run on the server; its hard items must pass. List-Unsubscribe
carries the link and a `mailto:` (sender's address, subject "unsubscribe"; Mail acts on DMARC pass).

**Welcome emails (2026-12-22, `welcome.ts`).** `welcome: { form, days }` (`PATCH /campaigns/:id`) on a
draft without a list: once started it goes to each person who confirms on that sign-up form (`''`:
any), 0 to 60 days after, until paused or cancelled; the ordinary run does the rest. Who signed up
before its start, or came due over a week ago, gets none. No approval is asked.

**Emails on a date (2026-12-22, `dated.ts`).** `onDate: { list, field, days, yearly }` sends to each
person of a list once, up to 90 days before (negative) or after the date in that field, between 9:00 and
20:00 company time; `yearly` ignores the year. Dates read year first; others count as `unread`. Its
start counts the list again and asks for a yes by everyone with a date; past that number, or without
its list or field, it pauses. Three days late, it is not sent.

**The list, the builder and the results (2026-12-21).** A slim list; a draft opens in a builder (autosave, Duplicate, A/B subject test); a sent one shows its results. Steps: [a campaign step by step](docs/a-campaign-step-by-step.md).
