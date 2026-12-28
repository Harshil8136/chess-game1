# @oltrem/campaigns

Bulk email: a message written in the portal, sent to a saved list, in chunks within a
daily limit the email provider's plan allows. Every message carries one-click
unsubscribe (RFC 8058); addresses that unsubscribe, complain or bounce
are kept on the company's do-not-mail list and never mailed a
campaign again. A campaign sits at a place of the company; the roles held there decide who may
read, write and send it, from a sender on a domain that passes its check.

Every five minutes the engine hands each due campaign's next people to the email
module's bulk pipe, within the plan, the day's limit and the campaign's pace. At the plan's emails for the month
(`settings.plan_stop`, the Vendor's) campaigns wait until the 1st; what a service of
the client's own sends neither counts nor waits. An answer
that never came is resent under its key or left to a person; three refusals in a row, or spam
and bounces past the providers' limits, pause it with an alert. A large send waits for an approver (the Owner's own yes if nobody else may), its design as asked (1052). When done, the starter is emailed how it went.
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

**Consent and the gate (2026-12-20).** A campaign's people come only from a saved list
(or a form, below). Only people whose consent record (`email_consent`) allows marketing on the
send date get it, checked again before each send (else "no consent for marketing"); a campaign `topic` (1038; a group brings its own) also skips who chose other topics or none. The footer is locked: business name, mailing address
and a contact from `quotes.business_details` (or Invoices', or `campaigns.business_*`), the optional
`campaigns.footer` line and the unsubscribe link; its page links the preference page and withdraws or resumes consent. `gate.ts` is the
check Schedule and Send now run on the server; its hard items must pass. List-Unsubscribe
carries the link and a `mailto:` (sender's address, subject "unsubscribe"; Mail acts on DMARC pass).
Sealed secrets (`secrets`) and links with a key version are read; the next release writes them.

**Welcome emails (2026-12-22, `welcome.ts`).** `welcome: { form, days }` (`PATCH /campaigns/:id`) on a
draft without a list: once started it goes to each person who confirms on that sign-up form (`''`:
any), 0 to 60 days after, until paused or cancelled. Who signed up
before its start, or came due over a week ago, gets none. No approval is asked.

**Emails on a date (2026-12-22, `dated.ts`).** `onDate: { list, field, days, yearly }` sends to each
person of a list once, up to 90 days before (negative) or after the date in that field, between 9:00 and
20:00 company time; `yearly` ignores the year. Dates read year first; others count as `unread`. Its
start counts the list again and asks for a yes by everyone with a date; past that number, or without
its list or field, it pauses. Three days late, it is not sent. The To line
(`who-parts.tsx`) offers all three: list, sign-ups, date.

**The list, the builder and the results (2026-12-21).** A draft opens as its letter, typed there (autosave, A/B test); a sent one shows its results. Steps: [here](docs/a-campaign-step-by-step.md).
