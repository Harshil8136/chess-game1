# @oltrem/checklists

What a place does every day, with proof: opening, closing, fridge temperatures, a safety round. Staff
fill the day's list in on their phone, a manager is told when one is late or a number is out of
range, and the record is there for an inspector. An add-on, off on a new portal.
`createChecklists` takes the database, the bucket for photos and the company clock. Three
capabilities on bit plane 49, read at the list's place: `checklists.read`, `.fill` and `.manage`.

| Part | What it is |
|---|---|
| List | A place, a name, its weekdays, the hour it is due, who is told, and up to 40 steps |
| Step | Ticked, or proved with a number (with a lowest and a highest) or a photo |
| Day | Kept from its first answer, with the steps as they were that day; a change of steps shows from the next day |
| Open | Today, and yesterday until noon; then it is missed, and only read (`KIT-E-5301`) |
| Told | One email a day for a late list (job `checklists.late`), and one when a number is out of range |
| Record | Fourteen days a page, and a month as CSV; a list taken away keeps its record |

`/ui/ck-fill.js` sends the answers one after another and keeps them while the portal cannot be reached;
without it each is a form. Routes are under `/api/checklists`, their shapes in `src/types.ts`,
limits in its `LIMITS`.
