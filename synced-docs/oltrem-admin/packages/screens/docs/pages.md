---
title: "@oltrem/screens: the pages, Home to forms"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/screens.tsx, start.tsx, look-page.tsx, looks.ts, parts.tsx, section-settings.tsx, records.tsx, forms.tsx]
---

# @oltrem/screens: the pages, Home to forms

> Part of [the @oltrem/screens README](../README.md).

## The pages

| Path | Shows | Reads |
| --- | --- | --- |
| `/` | The Vendor before a company exists: the company form, its first Owner the one setup named (`GET /api/iam/setup-people`). Anyone else: Home built from the parts that are on, never an empty box (`HomeBody`). Head: greeting, one sentence, period chips (`?period=`, 7 days by default). Up to four figures with their bars and at most one invitation (the pencil picks, kept in the person's prefs `tiles`); Needs you with up to two buttons a row, shown only if the person holds the capability (`/do/needs-you`); This week, seven days to press (`?day=`); up to two lists of the newest; What changed (`audit.since`, `POST /do/seen`). While steps are open, the setup card (`SetupCard`: the next one opens in place; `POST /do/get-started`; Hide). A new portal (`firstDay`: under two figures and three steps done) leads with the steps, then things to start (`StartsBox`) | `/api/iam/me`, then each module's `onboarding`, `todo` and its figures `GET /api/<module>/home[/<id>]?period=` together; `/api/users/me/seen`, `/api/audit/since?at=`, `POST /api/users/me/prefs` |
| Any module page, `/records`, `/forms` | Before the company exists: the company form (the Vendor) or "This portal has no company yet"; the portal's own pages still open | `/api/iam/me`, `/api/iam/setup-people` |
| `/search?as=json&q=` | The palette's JSON after a 250 ms pause, two letters on: sections (name, line, `keywords`), settings, roles, locations, then each module that searches as the person. Each `NAV` entry's `actions` show under Actions (five before typing); `?open=<id>` opens a page's dialog once | each `/api/<module>/search` |
| `/look` | **Appearance**, five tabs (AI, `?tab=ai`, is core-ui's `AiLookForm`, also drawn at `/ai/settings?show=look`, saved by `POST /do/nav`): own picks show at once, kept on Save; for everyone waits in a bar until Publish (`PUT /api/settings/look/…`, `look.lock` for a Lock); the Menu tab saves `PUT /api/settings/menu`. `GET /look/logo-colours`, `/look/mine`, `/look/of/:id` (Users); `/ui/look.js`, `/ui/look.css` | `/api/iam/me?holds=` |
| `/notifications?show=&before=` | Waiting for you (`POST /notifications/do`: Approve, Done, Undo), then Today, Yesterday, Earlier; 30 a page; `/:id` marks read and opens; `/told`: how you are told by what happens, when emails wait (`/told/waits`), main inbox (`gmail-filter.xml`, `portal-contact.vcf`, `POST …/primary-test`) | `/api/users/me/notifications`, `.../choices`, `.../times`, `GET /api/email/primary`, `POST /api/email/primary/test` |
| `/settings/home` | Settings home, the set's first tab, for `settings.read`: search, then every settings page the person may open as a row under its area (Company, People, Sign-in and security, Brand, Customers, Apps and features, AI, Health, System; sheet `smp`), each with where it stands, and Needs you | `/api/iam/me`, memory |
| `/settings/section/:id?s=&show=changed&q=` | A section's Settings tab (`settings-pick.tsx`), last in its row: one row for each option and setting, its group's name in the margin, a sample behind More (`settings-picture.tsx`), `s` lights a row; changes wait in the one Save line (`/ui/lf.js`), as on `/settings?all=1`. Then **Set up**, the pages opened under it (`under`). Forms send `to`. For an Owner, the Vendor, or whoever may open a page under it | `/api/settings/values`, `/api/settings/parts` |
| `/settings/parts?q=` | Features, for `settings.parts` holders: search; one card, a group per area ("n of m on"), switches that act at once (`/ui/features.js`: one PUT per 1.5 s of presses, Undo toast, one dialog before a switch-off that takes others); extras indented; core parts folded; no script: a form (`?also=`) | `/api/settings/parts`, `PUT` |
| `/calendar?day=`, `/calendar/day?day=` | Calendar, once two parts with a `calendar` are on: a row a person, two at once and days off marked, jobs with no day on top; the day by the hour (`/ui/oc.css`) | `/api/<module>/calendar` |
| `/from-message` | A pasted message read by plain rules (core-ui `messageParts`): contact, field job or task, an answer to read; nothing is sent (`/ui/fm.css`, `/ui/fm.js`) | the parts' own routes |
| `/settings/customers-see?see=&tone=&size=&words=` | What customers see, for `settings.manage`: each email and page of the parts that are on (a module's `views`), drawn as the real one; the company's own greeting, words and last line; Send me one (`/ui/customers.js`, `/ui/cw.css`) | `/api/email/views`, `PUT …/values/email.letter_words` |
| `/start?kind=` | Set up your business, for `settings.parts` holders: kind, name, logo, colour, the team (20 at most) and one button; the portal drawn beside, on a phone behind See it. `/ui/setup.js` posts `step=kind`, `look`, `team` in turn, a plain form all at once; a failed step is named and can be pressed again. Then Home | `/api/settings/parts`, `/api/settings/look`, `/api/iam/roles`, `/api/iam/invitations/many`, `/api/records/lists` |
| `/setup/company` | The first Owner's invitation link with Copy; a refusal keeps what was typed (`companyRefusal`) | `POST /api/iam/tenant` |
| `/accept?token=` | One card under the logo (`door.tsx`), as any page is without an account: who invited, colleagues, three lines of what the role does, **Join** (to `/?done=joined`); one that ran out asks its sender for another; no account names the address; a refusal, its next step | `/api/iam/invitations/mine`, `accept`, `ask-again` |
| `/records?from=` | Every visible list as a tile with its last three records, 24 at a time; with none yet, the new list itself | `/api/records/lists/tiles` |
| `/records/new?start=` | One box for column names or pasted rows, the list drawn beside it (`lists-text.ts`) | `/api/records/lists` |
| `/records/:id?q=&field=&value=&sort=&dir=&view=&add=&page=` | One list (`lists.tsx`): a table whose cells change in place (`/ui/lists.js`), the last added first, or a board by its first choice; Add, columns, rows pasted or from a file (`/ui/lists-new.js`), icon | `/api/records/lists/:id`, `items`, `board` |
| `/records/:id/items/:item` | One record (`lists-record.tsx`), each value changed in place; Remove | `.../items/:item` |
| `/records/:id/fields` | The columns (`lists-columns.tsx`): a line each, opened to change or remove it; up, down; Add a column | `/api/records/lists/:id` |
| `/records/:id/settings` | The list's name and who can see it; Remove an empty list | `/api/records/lists` |
| `/forms` | None yet: six ready forms, each drawn as you press it, fields to untick, Create the form. Then the visible forms, how each is doing and whether it is open | `/api/forms/forms` |
| `/forms/new?start=` | Name, location, a ready form (`forms-start.tsx`) | `/api/forms/forms` |
| `/forms/:id?view=&mine=&q=&page=`, `/forms/:id/entries/:entry` | The answers (`forms-answer.tsx`, `forms-about.tsx`): the list (To answer, Answered, All; Unread, own, search) beside the person: words, facts, quote, visit, task, client, reply (10 s to undo), notes | `/api/forms/forms/:id`, `entries`, `.../read` |
| `/forms/:id/design` | The form as its own editor (`forms-maker.tsx`), saved as it is changed; its settings; Remove | `/api/forms/forms/:id`, `/fields` |
| `/forms/:id/online` | The website code, a new address | `/api/forms/forms/:id` |
| `/forms/:id/try` | The form as a website shows it | `/hooks/forms/:key` |
