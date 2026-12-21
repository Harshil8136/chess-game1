# @oltrem/survey

Customer satisfaction in one tap. Someone asks a customer how it went (a case, a job, an invoice, a
booking); the customer gets an email with a link, opens it with no sign-in and taps a number from 1
to 5. The page shows CSAT (the share of 4 and 5 among the answers), the average, how many answered
of how many were asked, a column for each month on the company's clock, and the latest answers. An
optional add-on, off on a new portal until the Vendor ticks it on the Parts page.

## Using it

```ts
const survey = createSurvey<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  send: async (env, message) => { /* the plain email send, once by message.key */ },
  timeZone: companyClock,
});
const modules = [iam.module, /* ... */ withPages(survey.module, surveyPages)];
// An automation step "Ask for a rating": actions: [surveyAction(survey)]
```

It returns `store`, the manifest and `origin(env)`. No binding, secret or variable. Two capabilities on
bit plane 46, read at the company itself: `survey.read` (see the scores) and `survey.send` (ask).
The error `KIT-E-4801` (already asked) is the module's block, `48xx`.

## How it works

| Part | What it is |
|---|---|
| Ask | `POST /api/survey/asks` `{ to, about, label, ref? }`: one row in `survey_asks`, then one email with the link `/hooks/survey/<token>`. The row is written first and the email's key is the ask's id, so it is sent once. A send that fails closes the link |
| Token | 32 random letters and digits; only its SHA-256 hash is kept. The link works 30 days |
| Twice | The same address asked about the same `ref` (or, with none, the same label) while unanswered within 7 days is refused, `KIT-E-4801` |
| Page | `GET /hooks/survey/:token`: the label and five one-tap buttons, each a small form, labelled "1 of 5, very unhappy" to "5 of 5, very happy". No script, no cookie, never cached; nothing about the customer |
| Answer | `POST /hooks/survey/:token` records the score once. An answered, expired or unknown link, a bad score or a body over 4096 characters answers 404 with nothing said |
| Comment | `POST /hooks/survey/:token/comment` once, 1000 characters at most, within an hour of the answer |
| Summary | `GET /api/survey/summary?months=12`: CSAT, average, asked and answered by month, the last 30 days and the latest 50 answers |
| Action | `surveyAction(survey)` is the automation action `survey.ask` (fields To, About, What it is about; To may be `{{details.email}}`). It needs the portal's address: the Survey routes keep it in `oltrem_meta` (`survey.origin`, written only when it changes), so the Survey page must have been opened once |
| Audit | `survey.ask` for each ask and `survey.answer` for each score, with no address |

Personal data: `survey_asks.to_email` holds the customer's address and `comment` what they wrote.
Table `survey_asks` comes from `migrations/0200_survey.sql`.
