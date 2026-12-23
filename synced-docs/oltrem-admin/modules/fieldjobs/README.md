# @oltrem/fieldjobs

Jobs at a customer's address: planned for a time and a person, done on a phone on site (steps with
photos, parts and time, what was done, a signature), then a draft invoice. An
add-on, off on a new portal. `createFieldJobs` takes the database and bucket, the clock and
currency, and optionally `send`, `crm` and `invoice`; a part left out is not offered. Its two
capabilities, on bit plane 47, are read at the job's place. Its error block is `52xx`.

| Part | What it is |
|---|---|
| Who | A manager does all; the person given a job does it on site and finishes it |
| State | planned, doing, done, cancelled: conditional writes, so two presses are one |
| Time | A day and start on the company's clock, kept in UTC, or none yet; late 15 minutes after its start. Overlaps are said, never refused |
| Day | Everybody's jobs on a board; one without a time gets it by a press on a free space. A new job is read from one line (`typed-job.ts`), a part too (`typed-part.ts`) |
| Repeats | Finishing or cancelling a visit plans the next, once, counted from its day (the 31st comes back after a short month); cancelling may stop them |
| Sign | A name, with a drawing kept as path data. A change of lines or report clears it |
| Photos | JPEG, PNG or WebP, 10 MB, 30 a job, in the bucket under `fieldjobs/`; one of a step ticks it |
| Invoice | A finished job with lines and a client email makes one draft; voiding it frees it. On the story line it is the Visit (`story.ts`) |
| Personal data | The client's name, email, phone, address, photos and signature; a privacy request finds them by email |

Routes: `/api/fieldjobs`; shapes: `src/types.ts`.
