# @oltrem/announcements

Notices to the people at a place ("New safety rule: gloves on in the store room"). A notice belongs
to a place, whose roles decide who sees and who posts it. It waits on each person's Home until read;
one that must be confirmed takes "I have read it", and posters see who has and when: the record a
new rule needs.

## Using it

```ts
const announcements = createAnnouncements<Env>({ bindings: (env) => ({ db: env.DB }) });
const modules = [iam.module, /* ... */ withPages(announcements.module, announcementsPages)];
```

It returns `store` and the manifest and stands on IAM and the audit log; `send` and `outbox` carry the
reminders. No binding, secret or variable. Two capabilities on bit plane 20, read at the notice's place: `announcements.read` (see,
mark read, confirm) and `announcements.post` (post, change, remind, remove, see who has read).

## A notice

Limits are `LIMITS` in `src/base.ts`: title 200, text 8,000. `shownUntil` is its last day, or none
until removed. The poster has read it. Words somebody else confirmed cannot change (`KIT-E-0422`):
the record would lie. A removed notice keeps its reads and is there for the place's posters only.

A reminder goes to who has not read it, by the notice each person chose, and stands first on Home;
once in 20 hours a notice, five people a go through the outbox.

## Pages and routes

| Path | Shows |
|---|---|
| `/announcements` | Everybody's Home beside the open one (`?open=`): who read it, who has not, **Remind** |
| `/past`, `/removed` | A card a notice, with the readers' faces |
| `/announcements/write` | Four starts, and Home as people will see it; also the first day's page, and `?change=` |
| `/announcements/:id` | It whole, and who read it and when |

| Route | What it does |
|---|---|
| `GET /posts` (`view`, `open`), `GET /posts/:id` | The list with each notice's `seen`; one, with `readers` and `missing` |
| `POST /posts`, `PATCH /posts/:id` | Posts, changes |
| `POST /posts/:id/read`, `/remind`, `/restore`, `DELETE /posts/:id` | Reads or confirms once; reminds; puts back; removes |
| `GET /places` | Where the person may post, and how many read there |

Home names four unread notices with their button, and counts the rest. Who sees a place's notices is
`audienceOf` in IAM. For automations, `store.make(env, tenantId, { title, body, mustConfirm?,
shownForDays?, key })` posts at the company once per `key`, by `system`. Audited, refusals too:
`announcements.post`, `.change`, `.remind`, `.read`, `.confirm`, `.remove`, `.restore`.

## Tables

`0028`, `0233` (removal), `0254` (kind, last reminder): `announcements_posts`, `announcements_reads`.

Not built: an email to everybody on posting (an automation does it); an automation's notice at a
place other than the company; files (a link does it).
