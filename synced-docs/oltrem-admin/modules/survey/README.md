# @oltrem/survey

A client gets an email with five faces; a face opens a page, no sign-in. Survey shows the answers as faces by month or as their words, an unhappy one first until
somebody called or made a task, with the share of 4s and 5s by month and by who did the job (from
ten answers). Its Ask tab lists the clients whose work just finished. An add-on, off on a new portal.

Two capabilities on bit plane 46
(company level): `survey.read` (see the scores) and `survey.send` (ask).
Errors: `4801` already asked, `4802` nobody picked can be asked. Personal data:
`to_email`, `client`, `comment`.

## How it works

| Part | What it is |
|---|---|
| Ask | `POST /api/survey/asks` `{ to, about, label, ref? }`: one row in `survey_asks`, then one email, sent once by the ask's id. A send that fails closes the link. `clients` (the CRM) says whose address it is and who did the job |
| Finished work | `GET /finished` (`ask.ts`): projects done, cases solved and invoices paid in 14 days, as the person may see, one a client. `POST /finished` asks those picked, 4 a press (9 queries an email) |
| Ask by itself | Ready-made automations (`/api/automations/ready/:id`); with a `ref`, once a record |
| Email | `ask-mail.ts`: a letter (core-module `Letter`): the work, the question, the faces as pictures (`/face/:n`). A face only picks (`?face=`), as mail scanners open links |
| Token | 32 random characters, kept hashed; 30 days |
| Model | `GET /survey/model`: what both ways draw: half a year's answers, open asks, who may be asked; `/api/survey/stamp` dates it |
| Twice | The same address and `ref` (or label), unanswered within 7 days, is refused |
| Public reviews | The addresses in the setting `survey.review_pages` (three at most, set on the Ask tab) are offered on the last pages to everyone who answers. `/:token/review/:n` counts the first press in `review_at` and goes on (0324) |
| Page | `/hooks/survey/:token` (`client-page.ts`): no script or cookie. The score is kept once; words follow within the hour. A used or old link answers 404 |
| Follow | `POST /answers/:id/follow` `{ how }`: `call`, `task`, or `none` to undo, for a 1 or 2 |
| Show | `POST /answers/:id/show`: one email asks may their words be shown, once |
| One record | `GET /asks?about=case&ref=<id>`: its last ask and answer, and whether to ask; a solved case shows it |
| Who | The doer is named to them and who sees the CRM team |
| Action | `surveyAction(survey)` is the automation step `survey.ask`. The portal's address for it is kept in `oltrem_meta` |

How people answered never decides who is offered a public review (review gating is forbidden).
