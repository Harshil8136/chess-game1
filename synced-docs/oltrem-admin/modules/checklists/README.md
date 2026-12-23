# @oltrem/checklists

What a place does every day, with proof: opening, closing, a safety round, or anything the client writes. Staff
fill the day's list in on their phone, a manager is told when one is late or a number is out of
range, and the record is there for an inspector. An add-on, off on a new portal.
`createChecklists` takes the database, the bucket for photos and the company clock. Three
capabilities on bit plane 49, read at the list's place: `checklists.read`, `.fill` and `.manage`.

| Part | What it is |
|---|---|
| List | A place, a name, its weekdays, the hour it is due, who is told, and up to 40 steps |
| Step | Ticked, or proved with a number (with a lowest and a highest) or a photo. A number may have up to 4 ready answers for when it is out of range, and offer the last one with one press |
| Today | What is out of range until somebody says what was done, a mark a step, and 14 days of every list |
| Day | Kept from its first answer, with the steps as they were that day; a change of steps shows from the next day |
| Open | Today, and yesterday until noon; then it is missed, and only read (`KIT-E-5301`) |
| Told | One email a day for a late list (job `checklists.late`, asleep until the next hour), and one when a number is out of range |
| Record | A month of one list, a chart a number, and a month of all as CSV; a list taken away keeps its record |
| Privacy request | What the person answered, with notes and whether there is a photo |

An answer keeps who gave it until another replaces it, which the audit log says. Every name, step and ready answer is the client's own: no code knows a list by its name.
`/ui/ck-fill.js` sends the answers one after another and keeps them while the portal cannot be reached,
`/ui/ck-number.js` is − and + of a number; without them each is a form. Routes are under `/api/checklists`, their shapes in `src/types.ts`,
limits in its `LIMITS`.
