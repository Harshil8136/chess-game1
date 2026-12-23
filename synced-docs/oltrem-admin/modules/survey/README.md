# @oltrem/survey

Customer satisfaction in one press. A client gets an email with five faces; a face opens a page, no
sign-in. Survey lists the answers, an unhappy one on top until somebody called or made a task,
beside the share of happy ones (CSAT: 4 and 5) by month and, from ten answers each, by who did the
job. Its Ask tab lists the clients whose work just finished. An add-on, off on a new portal.

`createSurvey` returns `store`, the manifest and `origin(env)`. Two capabilities on bit plane 46,
read at the company itself: `survey.read` (see the scores) and `survey.send` (ask).
Errors are `48xx`: `4801` already asked, `4802` nobody picked can be asked.

## How it works

| Part | What it is |
|---|---|
| Ask | `POST /api/survey/asks` `{ to, about, label, ref? }`: one row in `survey_asks`, then one email, sent once by the ask's id. A send that fails closes the link. `clients` (the CRM) says whose address it is and who did the job |
| Finished work | `GET /finished` (`ask.ts`): projects done, cases solved and invoices paid in 14 days, as the person may see, one a client. `POST /finished` asks those picked, 4 a press (9 queries an email) |
| Ask by itself | The ready-made automations, switched by `/api/automations/ready/:id`. With a `ref` a record is asked about once |
| Email | `ask-mail.ts`: a letter (core-module `Letter`): the work, the question, the faces as pictures (`/face/:n`). A face only picks (`?face=`): mail scanners open links, so the page's button answers |
| Token | 32 random letters and digits, kept as a SHA-256 hash; 30 days |
| Twice | The same address and `ref` (or label), unanswered within 7 days, is refused |
| Public reviews | The addresses in the setting `survey.review_pages` (three at most, set on the Ask tab) are offered on the last pages to everyone who answers. `/:token/review/:n` counts the first press in `review_at` and goes on (0324) |
| Page | `/hooks/survey/:token` (`client-page.ts`): the work, a first name, five faces; no script or cookie. The score is kept once; words to press or type follow within the hour, and a second press goes on from there. A used or old link answers 404 |
| Follow | `POST /answers/:id/follow` `{ how }`: `call`, `task`, or `none` to undo, for a 1 or 2 |
| Show | `POST /answers/:id/show`: one email asks whether their words may be shown; yes or no, once |
| One record | `GET /asks?about=case&ref=<id>`: its last ask and answer, and whether to ask; a solved case shows it |
| Who | Names who did the job only to them and to whoever may see the CRM's team |
| Action | `surveyAction(survey)` is the automation step `survey.ask`. The portal's address for it is kept in `oltrem_meta` |

How people answered never decides who is offered a public review (review gating is forbidden). Personal data: `to_email`, `client`, `comment`.
