# Oltrem

**A business's own admin portal, on Cloudflare's free plan.** Each client gets one Cloudflare
Worker with one database, one file bucket and one cache, and a small repository with this kit
inside. Permissions are fully dynamic, providers are rows of data, and every part is written so
an AI agent can work in it safely. This repository is the kit itself.

| What is in a portal | |
|---|---|
| **Sales and clients** | CRM for the whole client lifecycle (contacts, companies, deals, cases, projects, boards, reports), quotes and invoices with their PDFs and private links, products and price breaks |
| **Operations** | shipping, receiving and manufacturing (add-ons), approvals, tasks, bookings, assets, time off, time clock, shifts, expenses |
| **People and access** | users, roles, groups, places, sign-in with Google, API keys for AI apps with Key Shield, the audit log |
| **Content and messages** | files with Google Drive, forms, records, announcements, email and campaigns (Oltrem Mail) |
| **Watching the business** | Needs you, website analytics and Search Console, backups, health, alerts, automations |

32 modules in all; [the roadmap](./docs/roadmap.md) groups them into editions.

## Where things are

| Folder | What it holds |
|---|---|
| `packages/` | the core every portal runs on: HTTP and routing, settings, the audit log, jobs, the outbox, crypto, the screens and their look (`core-ui`), and the `oltrem` command-line tool (`cli`) |
| `modules/` | one folder per feature (`crm`, `quotes`, `iam`, ...), each with its code, pages, tests and README |
| `templates/` | `client`, what a client's repository is, and `module`, the start of a new module |
| `vendor/mail/` | Oltrem Mail, packed from its own repository |
| [`docs/`](./docs/README.md) | where things stand, the architecture, the reference pages and the phone tests |
| [`archive/`](./archive/records/README.md) | dated records of each change, and decided proposals |
| `scripts/` | the gates of `pnpm verify`, the installer and the start page |
| `config/` | the registries and budgets the gates read, and the shared TypeScript and test settings |
| `start/` | the double-click start files |
| `.claude/`, `.agents/` | skills and review agents for Claude Code and Antigravity |
| `.github/`, `.changeset/` | the verify workflow and the docs mirror; release notes waiting for a release |

Each package keeps its release notes in its own `CHANGELOG.md`.

## Getting started

You need Windows, macOS or Linux and an internet connection; everything else is installed for
you.

1. **Get the kit:** clone this repository (the easiest way to get updates), or download the ZIP
   from GitHub's **Code** button.
2. **Double-click the start file** in `start/`:

   | System | File | The first time |
   |---|---|---|
   | Windows | `start/windows.cmd` | If Windows warns, choose **More info**, then **Run anyway** |
   | macOS | `start/mac.command` | Right-click it and choose **Open** |
   | Linux | `start/linux.sh` | Choose **Run**, or run `./start/linux.sh` |

3. It checks for **Node.js 22.12** and offers to install it (winget on Windows, Homebrew on a Mac).
   The first time it installs the kit (a few minutes, nothing installed for the whole computer);
   a failed install is diagnosed and retried by itself (`scripts/lib/install.mjs`).
4. **Every start** brings in the newest kit from GitHub (never over your own changes), installs
   what it needs (a changed package list or Oltrem Mail package too) and runs the checks. Commits
   made on this computer (an editor's work) are merged with the kit's; when both changed the same
   lines, or a new change touches a file changed here, git changes nothing and the page names why.
5. **The start page** opens in your browser:
   - **Run the portal:** **Local** (a new portal with its own data, at an address such as
     <http://localhost:8787>) or **Production** (your real portal on this computer, on its live
     data: every save is real). The last pick starts by itself next time. Local can also be
     opened on this Wi-Fi or anywhere, behind a code
     ([sharing it](./templates/client/README.md#sharing-it-with-other-devices)).
   - **This computer:** the kit's version and the checks; a check that needs a look says how to
     fix it. **Check again** runs the whole start again.
   - When something stops, **Need a hand?** has **Copy the details**, ready to paste to Claude
     (also in `.oltrem/report.txt`; each run's log is in `.oltrem/runs/`).

**A real client's portal on Windows:** double-click `start/live-windows.cmd`: the same first
steps, then Cloudflare's sign-in, a typed yes, and the portal on its live data. Keep the window
open while you use the page; closing it stops everything.

Putting a portal on Cloudflare is `npm run setup`, and every push to the kit reaches the live
portals by itself (the fleet).

### The same in a terminal

With Node 22.12 or newer, from this folder:

| Command | What it does |
|---|---|
| `npm install` | installs the kit (npm fetches the pnpm version `package.json` names) |
| `npm start` | the start page |
| `npm run dev` | the portal on this computer ([first run](./templates/client/README.md#on-your-own-computer)) |
| `npm run live` | a client's real portal on this computer, after a typed yes ([`oltrem live`](packages/cli/docs/oltrem-check-files-dir.md#oltrem-live---portal-worker---yes)) |
| `npm run update` | gets the newest kit the same way a start does, installs what changed and says what is new |
| `npm run setup` | puts the portal on Cloudflare, with questions and progress in a page (`npm run deploy` in the terminal) |
| `npm run verify` | the gate every change passes before it is pushed ([what it runs](./docs/reference/verify.md)) |

## Working here

Every agent and person starts at [ai.md](./ai.md); [rules.md](./rules.md) holds the rules in
full. Claude Code reaches it through `CLAUDE.md` and `.claude/`; Antigravity through `AGENTS.md`
and `.agents/` (copied by `pnpm agents:write`); the others through `AGENTS.md`. Where the work
stands, and every document, is in [docs/README.md](./docs/README.md).

## Licence

[Oltrem Licence 1.0](./LICENSE), source-available: free for personal use and for organisations
under one million US dollars a year, a commercial licence above that, and no change to the code
without the licensor's permission ([in plain words](./docs/licence.md)). The kit is not open
source.
