# @oltrem/forms

Forms for the company's website (contact, quote requests, feedback, sign-ups, any other), designed
with no code, pasted onto the website, and an inbox where answers are taken, answered and tracked.
Nothing in it knows one kind of business from another. Shown as Website forms; off at first.

## Using it

```ts
const forms = createForms<Env>({ bindings, send: (env, message) => sendEmail(env, message) });
const modules = [iam.module, forms.module /* , ... */];
```

It returns `store` and the manifest; it stands on IAM. `send` is the email module's (`forms.message`);
without it no email goes out. `onAnswer(env, answer)` is called after each public answer is saved
(`tenantId`, `formId`, `formName`, `entryId`, `at`, `answers`, `came`), out of the sender's wait, errors to
`report`; the portal joins forms to other parts there (the client template feeds the CRM).

Four capabilities on bit plane 11, read at the form's place (an IAM scope; a role there or above
decides, as for `@oltrem/records`): `forms.read` (a form and its answers), `forms.handle` (take,
mark, note, reply), `forms.remove` (answers) and `forms.design` (make, change, new address, remove
with answers). A form the person may not see is `KIT-E-0404`; one whose place was removed belongs
to the company.

## The public address

`GET /hooks/forms/<key>` is the form's own page (`src/public-form.ts`): the company's mark, the
questions, each fault said under its field; inside a website (`Sec-Fetch-Dest: iframe`) the card
alone, always light. It is the one page other https sites may frame (`framed`), it reads no session
and tells the page around it only its height. A website posts to the same address, before sign-in. The key is 16 random
letters and digits, replaced on demand (the old one then stops). The portal's door must let `hooks`
through; `npm run deploy` prints that step. Limits are `LIMITS` in `src/limits.ts`.

| Check | What happens |
|---|---|
| The key | Names a form taking answers, else `404` |
| The body | Form encoding (either kind) or JSON, 512 KB; with a file field, multipart up to 20 MB with its length told; fields the form does not ask are ignored |
| Each value | Needed ones present (a needed box ticked); number, date, email, phone, one of the choices, text within its length (`KIT-E-2301`) |
| The trap | `TRAP` (`_hp`), never filled by a person: a robot is thanked and nothing kept |
| The bot check | A `bot_check` field, one connected: no pass, `403`, nothing kept |
| The pace | `burst` (5) from one sender in `burstMinutes` (10), `daily` (500) answers or `dailyText` (5 million characters) for the form, one answer at most `answer` (40,000), then `429` (`KIT-E-2305`). The sender is a one-way digest of its network (an IPv6 address by its /64); the address is not kept |
| The answer | A browser gets the page again (what to fix, everything typed kept; or thanks, with the form's own words and up to 3 `steps`) or the form's page after sending; a script asking for JSON gets `{ "ok": true }` or the problem, from any website |

The people a form names (`notify`, 5 addresses) are emailed a link to the inbox, never what was
sent, once per form in `notifyMinutes` (15). With `copy` on (off at first) the sender gets their own
words back: one a day to an address, never when a link or a phone number was typed, never a file.

## Fields

`FIELD_KINDS`: short text (`text` 200), long text (`longText` 4,000), email, phone, number, date
(year-month-day), choice (2 to `options` 20), tick box, file (2026-12-21). A file field's files
(`files` 5 an answer) go through the `files` option to the portal's Files, at the form's place in
Website forms / the form's name, checked as any upload; the answer keeps each file's id,
name and size, and why any was not kept, and is kept either way. Without `files` a file field
takes nothing and is never needed. Removing an answer can move them to Files' Trash. A field's id comes from its name (`Your
name` is `your_name`). `fields` (20) a form, `forms` (50) a company (`KIT-E-2302`); names unique
(`KIT-E-2303`). A removed field stops being asked; old answers keep every value with the name the
sender saw.

## The inbox

| Part | What it does |
|---|---|
| Views | `VIEWS`: todo (new and open), new, open, done, all, unread; the ones the person took; a search; a page at a time, newest first. An answer is named by its first short text, email or phone |
| Taking | Taking, noting or replying to a new answer opens it |
| Replies | Emailed to the sender's first address from the company's address, answers back to the person; kept beside the notes (`KIT-E-2304` with no address or no email) |
| Read and unread | Unread for the team until first opened: bold, with its `unread` count from one grouped read. Marked once shown (`data-seen`), never by a prefetch. Not audited |
| First reply | `first_reply_at`: the first emailed reply from the answer's page, or Mail's sent reply to its address within 30 days (`store.mailReplied`). Shown as "Replied after ..." or "Not replied yet" |
| Download | `GET /forms/:id/export` (`forms.export`): CSV of up to `export` (5,000), oldest first, formulas defused; a cut file is named `-first-5000` |

## The screens

`/forms` with no form yet, and `/forms/new`: six ready forms (`READY`, packages/screens
`forms-start.tsx`), each drawn as a visitor sees it, its fields ticked in place. `/forms/:id/design`
(`forms-maker.tsx`, `/ui/form-maker.js`) is the form as its own editor: written and arranged in
place, a typed question's kind guessed from its words, each change saved at once and never over
somebody else's (`seen`). `/forms/:id/online` (`forms-online.tsx`): five website makers, own code or
none, each with its steps; a frame of the form's page or the plain code; a QR code; a test answer. One answer's page (`forms-answer.tsx`):
what they sent and the replies, its status, who has it, **Make a quote**, **Add a task**. The list has the switch of the ready-made automation `enquiry-draft` (`forms-self.tsx`); with it on, leave `crm.form_answers` off `quote`, or each enquiry gets two drafts.

## The routes

| Route | Needs | What it does |
|---|---|---|
| `GET /forms` | `forms.read` | The visible forms with new and total answers, the places where one may be made, and `reply` (newest 2,000 of 30 days: `answers`, `replied`, `medianMinutes`, `withinHour` %, `waiting`), one line above the list |
| `POST /forms`, `PATCH /forms/:id`, `DELETE /forms/:id`, `POST /forms/:id/key` | `forms.design` | Make (with starting fields); change name, line, place, open, words or page after sending, who is told (`seen`: refused when changed since, `KIT-E-2306`); remove with answers; new address |
| `POST /forms/:id/test` | `forms.design` | An answer made up here, status `test`: in All alone for a day, counted, exported and told nowhere |
| `POST /forms/:id/fields`, `DELETE /forms/:id/fields/:field`, `POST …/:field/move` | `forms.design` | Add at the end, remove, move up or down |
| `PUT /forms/:id/fields` | `forms.design` | The whole list, in order; a field sent with its `id` keeps it. Answers `ids`, `updatedAt` |
| `GET /forms/:id`, `/entries` (`view`, `mine`, `q`, `limit`, `offset`), `/entries/:entry` | `forms.read` | The form (with `botcheck`, the site key), its answers with counts and `waiting`, one with its notes, the CSV; `usually`: the middle of the last 30 replies' minutes |
| `POST /forms/:id/entries/:entry/read` | `forms.read` | `{ read: true }` (or no body) or `false`; 204 |
| `PATCH /forms/:id/entries/:entry`, `POST …/notes` | `forms.handle` | Mark, take or let go; a note, or an email reply |
| `DELETE /forms/:id/entries/:entry` | `forms.remove` | Removes it with its notes |

Module parts: search (forms by name or line, then answers by text, titled by sender), Needs you
(forms with untaken answers where the person holds `forms.handle`, oldest first), Reports under
Customers (answers, forms answered, not taken, per day and per form; the funnel's enquiries), the
privacy answer (every answer from or naming the address, with fields, state and notes), and a
customer's "Your messages" on `/account`: the newest 20 sent with their proved address, form, time,
state (Received, Being handled, Done) and staff's email replies, never the answer or notes.

Audited with ids only, refusals too: `forms.form-create`, `-update`, `-remove`, `forms.key-renew`,
`forms.field-add`, `-remove`, `-move`, `forms.fields-set`, `forms.form-test`, `forms.entry-update`, `-note`, `-remove`. An arriving
answer is the system's `forms.answer` (answer, form, place, nothing written), so webhooks and
automations hear of it.

## Tables and errors

| Migration | Adds |
|---|---|
| `0018` | `forms_forms` (place, name, line, fields as JSON, key, open, page after, who is told and when), `forms_entries` (values as seen, reply address, status, taker, sender digest, search text) and `forms_notes` |
| `0039` | An index on the reply address in lower case, for the account page |
| `0071` | `forms_entries.read_at`, every answer already in marked read, and the index `forms_entries_unread` |
| `0175` | `forms_entries.first_reply_at`, backfilled from reply notes; index `forms_entries_replied` |
| `0314` | `forms_forms.after_send`: the words after sending; `visits`, `prices`: answers ask for one (Field jobs, Estimating) |
| `0316` | The index `forms_entries_waiting`: `view=waiting`, new or open with no reply |

Block `2300`–`2399`: `KIT-E-2301` a value does not fit, `2302` the limit of forms or fields, `2303`
the name is taken, `2304` no email to answer, `2305` too many answers, `2306` changed by someone else. Not visible is `KIT-E-0404`,
not allowed at the place `KIT-E-0403`.

## Tests

`test/forms.test.ts` runs in the Workers runtime on a company with two places, four roles and five people; migrations `0071` and `0175` have their backfills tested.
