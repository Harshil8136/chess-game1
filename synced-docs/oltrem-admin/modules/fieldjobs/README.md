# @oltrem/fieldjobs

Jobs at a customer's address: planned, done on site, then a draft invoice. An add-on, off at
first. `createFieldJobs` takes the database, bucket, clock and currency, and optionally `send`, `crm` and `invoice`; a part left out is not offered. Two
capabilities, bit plane 47, read at the job's place. Errors `52xx`.

| Part | What it is |
|---|---|
| Who | A manager does all; the person given a job does it on site and finishes it |
| State | planned, doing, done, cancelled: conditional writes, so two presses are one; finishing takes the parts from Stock, reopening gives them back; Stock orders for open jobs (`used.ts`) |
| Time | A day and start on the company's clock, or none yet; late after 15 minutes. Overlaps are said, never refused |
| Day | Everybody's jobs on a board; a press on a free space sets a time. One line makes a job (`typed-job.ts`) or a part (`typed-part.ts`) |
| Repeats | Finishing or cancelling a visit plans the next, once, counted from its day; cancelling may stop them |
| Asked | A form answer asking for a visit (`asked.ts`) fills a job, photos copied. An email moves a visit or adds photos (`move-step.ts`) |
| Sign | A name, with a drawing kept as path data. A change of lines or report clears it |
| Photos | JPEG, PNG or WebP, 10 MB, 30 a job; one of a step ticks it. The first of the others is Before, the next After (`pictures.ts`). The client's yes to showing them is asked once, never set by AI apps; nothing is published |
| Invoice | A finished job with lines and a client email makes one draft; voiding it frees it. On the story line it is the Visit (`story.ts`) |
| Report | The visit as a PDF for the client: steps, parts without prices, up to 12 photos, the signature (`report-doc.ts`). A person sends it with a link of 14 days; sending again ends the old one |
| On the way | Said with when they are there (`way.ts`); by email or their own text, never sent by itself. Ends when the job moves, starts or after 6 hours |
| Reminder | Off until **Reminder the day before** is on under Features (`remind.ts`): from 9 to 19 the day before, one email to the client; a moved visit gets its own (`letters.ts`) |
| Equipment | What a client has (`units.ts`): model, serial, warranty, spot, and every job about it. The job's person picks one or adds one on site; a repeating job keeps its units; out of service, its past stays. |
| Personal data | The client's name, email, phone, address, photos, signature and equipment; a privacy request finds them by email |

Routes: `/api/fieldjobs`; shapes: `src/types.ts`.
