# @oltrem/core-module

The module contract of the kit (plan section 4.3): one manifest per feature, checked when it is
defined so a bad one fails the build. So far: the id and the version, the capabilities on their
bit plane, the API routes with their capability and schema, the event types a module handles, its
jobs, its flows, its health checks, the migrations it ships, the settings and errors it owns, and
the scheduled hook, its pages, its part of Home and public hooks (`pages`, `picture`, `home`, `hooks`), the money it
knows is coming (`ahead`), what a bank line may pay (`bank`), what it knows of a job's money and hours (`costing`), its stops on a job's line from question to money (`story`, joined by `storyOf`), photos (`src/photos.ts`); a customer letter's parts (`Letter`) and the email a module asks for (`PortalMail`). Words
in other languages and per-module docs are not on the manifest. A date is written with `dateWords(at, how)`, never `toLocaleDateString` or a formatter made per row (37 µs each); `dayIn(at)` is its day here. `short(text, max, what)` trims a text and refuses a long one.

## Contents

This README is split by section, so each part can be read whole.

| Part | Sections |
|---|---|
| [defining-a-module](docs/defining-a-module.md) | Defining a module; what the contract refuses; capabilities; public hooks; jobs, flows, health; Home and search |
| [reports](docs/reports.md) | Reports; Needs you; Get started; Bulk actions; Personal data; Customer parts; Pages |
| [csv-files](docs/csv-files.md) | CSV files; Calendar items; Pages to print; Amounts; Fields; Where a request came from; Migrations, settings and errors; Key recipes; Schemas; The event envelope |
