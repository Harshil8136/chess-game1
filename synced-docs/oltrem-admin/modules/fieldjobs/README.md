# @oltrem/fieldjobs

Jobs at a customer's address, planned for a time and a person, done on a phone on site, then a draft
invoice. An add-on, off on a new portal. `createFieldJobs` takes the database and bucket, the clock and
currency, and optionally `send`, `crm` and `invoice`; a part left out is not offered. Its two
capabilities, on bit plane 47, are read at the job's place. Its error block is `52xx`.

| Part | What it is |
|---|---|
| Who | A manager does all; the person given a job does it on site and finishes it |
| State | planned, doing, done, cancelled: conditional writes, so two presses are one |
| Time | A day and start on the company's clock, or none yet; late after 15 minutes. Overlaps are said, never refused |
| Day | Everybody's jobs on a board; one without a time gets it by a press on a free space. A new job has the day beside it and is read from one line (`typed-job.ts`), a part too (`typed-part.ts`) |
| Repeats | Finishing or cancelling a visit plans the next, once, counted from its day (the 31st comes back after a short month); cancelling may stop them |
| Asked | A form answer asking for a visit (`asked.ts`) fills a job, photos copied. An email moves a visit or adds photos (`move-step.ts`) |
| Sign | A name, with a drawing kept as path data. A change of lines or report clears it |
| Photos | JPEG, PNG or WebP, 10 MB, 30 a job, in the bucket; one of a step ticks it. The first of the others is Before, the next After (`pictures.ts`). The client's yes to showing them is asked once; nothing is published, and AI apps never set the yes |
| Invoice | A finished job with lines and a client email makes one draft; voiding it frees it. On the story line it is the Visit (`story.ts`) |
| Report | The visit as a PDF for the client: steps, parts without prices, up to 12 photos, the signature (`report-doc.ts`). A person sends it, with a link that works 14 days; sending again ends the old one |
| Reminder | Off until **Reminder the day before** is on under Features (`fieldjobs.remind`, `src/remind.ts`): from 9 to 19 the day before, one email to the client with when, where and who comes; a visit moved to another day gets its own. Letters: `src/letters.ts` |
| Equipment | What a client has (`units.ts`): model, serial, warranty, spot, and every job about it. The job's person picks one or adds one on site; a repeating job keeps its units; out of service, its past stays. A label's code opens its page, behind the sign-in |
| Personal data | The client's name, email, phone, address, photos, signature and equipment; a privacy request finds them by email |

Routes: `/api/fieldjobs`; shapes: `src/types.ts`.
