# @oltrem/fieldjobs

Jobs at a customer's address: planned for a time and a person, done on a phone on site (checklist,
photos, parts and labour, what was done, the customer's signature), then a draft invoice. An
optional add-on, off on a new portal. `createFieldJobs` takes the database and bucket, the clock and
currency, and optionally `send`, `crm` and `invoice`; a part left out is not offered. Its two
capabilities, on bit plane 47, are read at the job's place. Its error block is `52xx`.

| Part | What it is |
|---|---|
| Who | A manager does all; the person given a job does it on site and finishes it |
| State | planned, doing, done, cancelled: conditional writes, so two presses are one |
| Time | A day and start on the company's clock, kept in UTC, or none yet. Overlaps are said, never refused |
| Repeats | Finishing or cancelling a visit plans the next, once, counted from its day (the 31st comes back after a short month); cancelling may stop them |
| Sign | A name, with a drawing kept as path data. A change of lines or report clears it |
| Photos | JPEG, PNG or WebP, 10 MB, 30 a job, in the bucket under `fieldjobs/` |
| Invoice | A finished job with lines and a client email makes one draft; voiding it frees the job |
| Personal data | The client's name, email, phone, address, photos and signature; a privacy request finds them by email |

Routes are under `/api/fieldjobs`; their shapes are in `src/types.ts`. Tables come from
`migrations/`.
