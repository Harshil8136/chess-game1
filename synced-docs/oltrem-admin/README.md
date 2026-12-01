# Oltrem

A kit for building a client's admin platform on Cloudflare's free plan: one Worker per client
with one of each resource, permissions that are fully dynamic, providers defined as data, and
repositories an AI agent can work in safely. This repository is the kit itself.

- **Working here?** Start with [ai.md](./ai.md), the contract every agent and person reads
  first; [rules.md](./rules.md) holds the rules in full.
- **Following along?** [docs/README.md](./docs/README.md) says where things stand and indexes
  every document; the plan behind the work is linked from there.
- **Checking a change?** `pnpm verify` is the one gate; [what it runs](./docs/reference/verify.md)
  is generated from the gate list.

## Getting started

You need a computer with Windows, macOS or Linux and an internet connection. Everything else is
installed for you.

1. **Get the kit.** Clone this repository with git (the easiest way to get updates later), or
   download it as a ZIP from GitHub's **Code** button and unzip it.
2. **Double-click the start file** for your system, in the kit's folder:

   | System | File | The first time |
   |---|---|---|
   | Windows | `start-windows.cmd` | If Windows warns about it, choose **More info**, then **Run anyway** |
   | macOS | `start-mac.command` | Right-click it and choose **Open** |
   | Linux | `start-linux.sh` | Choose **Run** when asked, or run `./start-linux.sh` in a terminal |

3. **Node.js.** The file checks for Node.js 22 or newer. When it is missing, it offers to install
   it (with winget on Windows, Homebrew on a Mac); otherwise it opens the Node.js download page:
   install it, then double-click the file again.
4. **The first install.** The first time, it installs the kit (a few minutes). Its window says
   first what it does: the packages listed in `pnpm-lock.yaml`, downloaded from the public npm
   registry and checked against that file, saved in this folder, with nothing installed for the
   whole computer. Later starts skip this. When the install stops, it reads why and fixes what it
   can before trying again: a file the kit ships that does not match its fingerprint (a fault in
   the kit) brings in the newest kit first; a bad download clears pnpm's cache; a network drop is
   waited out twice; a file in use is waited for. A full disk, or a cause it cannot fix, stops with
   what to do (`scripts/lib/install.mjs`).
5. **Every start makes this computer ready.** In a git clone, it looks for a newer kit on GitHub
   and brings it in, around files changed here (such as the address a deploy writes); git changes
   nothing when a new change would touch one of them, or when this copy has commits of its own,
   and the page says so. It then installs what the new kit needs, builds the `oltrem` tool, and
   runs the template's checks (`oltrem doctor`, a few seconds).
6. **The start page** opens in your browser, **Run the portal** first, then This computer.
   - **It starts by itself:** the run picked last, Local on this computer or Production, starts at
     once, and Production opens the portal picked last with no question (the first time:
     Production with the template's own portal). **Stop** to pick another; Production pressed
     asks which portal. Sharing on the Wi-Fi or anywhere is always pressed. The pick is kept in
     `.oltrem/start.json` (ignored by git).
   - **Run the portal:** two big choices, **Local** (own data) and **Production** (live data), the
     last you picked kept for next time. Local's **Who may open it** is a sideways row; Production
     says first that every save is real. **Start** shows a panel with the address, how long it has
     run, **Open the portal**, **Copy** and **Stop**. A portal that was running and stops by
     itself starts again after 5, 10 and 20 seconds, with **Start it now** and **Do not start it**.
     Every run writes each line with its time to `.oltrem/runs/` (the newest 20 are kept), named
     on the page with **Copy**; the tool output has a filter and **Copy**. When the page loses the
     start window (a browser putting the tab to sleep, a network blip), it looks for it again for
     about a minute and reloads by itself; the window waits 20 minutes for it.
   - **This computer:** two lines: the kit (the newest, or how many changes it brought in just
     now, which open to show them) and the checks. A check that needs a look says what is wrong
     and how to fix it; a fix you type is one command with **Copy**. **Check again** does the
     whole start again without closing anything.
   - **Which data**, in full: **Local** is a new portal with its own data at a local
     address such as <http://localhost:8787> (no Cloudflare account), or **Production**
     (`npm run live`: a Cloudflare sign-in, then your real portal on this computer on its live
     database, files and cache, so every save is real; never a copy of its data). For Local,
     **Who may open it** picks Only this computer, This Wi-Fi or Anywhere: the last two are also
     open on other devices behind a code shown when it starts, on your network or at a temporary
     Cloudflare address (this needs `cloudflared` installed, and no account; see
     [sharing it](./templates/client/README.md#sharing-it-with-other-devices)).

   Putting a portal on Cloudflare is not on this page: it is `npm run setup` or `npm run deploy`,
   and every push to the kit reaches the live portals by itself (the fleet).

   What runs shows its steps under the cards as one log, and **Clear** takes it away; errors the
   portal reports while it runs gather in a small console there, each counted once. The header
   says Ready, Running, or how many things need a look.

**A real client's portal, on production:** on Windows, double-click `live-windows.cmd` instead.
It does the same first steps, brings in the newest kit, then runs `npm run live` (below):
Cloudflare's sign-in page the first time, a typed yes, then the portal on this computer on its live
data.

Keep the window the file opened while you use the page: closing it stops everything. If the page
does not open, the window shows its address, and if no browser opens it within two minutes, the
window asks the same choices by number. Each step keeps its full output in `.oltrem/`.

Each step says what it is doing while it runs, including what the tool it waits on says right now.
The start page repairs the kit's packages by itself when they are missing or older than the kit;
the portal on this computer moves to a free port when its own is taken, and tries once more when
it stops for a reason a second try can get past. When something still stops, the page says what
and why, and a **Need a hand?** box has **Copy the details**: what ran, on what computer, every
line the page showed and the last lines of each log, with keys hidden, ready to paste to Claude.
The same details are saved in `.oltrem/report.txt`.

### The same in a terminal

With Node 22 or newer, from this folder:

| Command | What it does |
|---|---|
| `npm install` | installs the kit (npm is all you need: it fetches the pnpm version `package.json` names) |
| `npm start` | the start page above |
| `npm run dev` | the portal on this computer; [the client template's README](./templates/client/README.md#on-your-own-computer) walks through the first run |
| `npm run live` | a client's real portal on this computer, on its live database, files and cache after a typed yes ([`oltrem live`](packages/cli/docs/oltrem-check-files-dir.md#oltrem-live---portal-worker---yes)) |
| `npm run update` | gets the newest kit and says what is new |
| `npm run setup` | puts the portal on Cloudflare with the questions and progress in a page |
| `npm run deploy` | the same, with the questions in the terminal |
| `npm run verify` | the gate every change passes before it is pushed |

### Working with an AI agent

Every agent starts at [ai.md](./ai.md), with the rules in full and the owner's standing orders in
[rules.md](./rules.md). Claude Code reaches it through `CLAUDE.md` and `.claude/` (its skills and
review checklists); Google Antigravity through `AGENTS.md` and `.agents/` (an always-on rule and
the same skills, copied by `pnpm agents:write`); the others through `AGENTS.md`. For visual work,
`npm run live` gives the agent a real portal to look at on this computer.

## Status and licence

Where the kit stands, phase by phase, is in [docs/README.md](./docs/README.md).

Licensed under the [Oltrem Licence 1.0](./LICENSE), a source-available licence: free for personal
use and for organisations under one million US dollars a year, a commercial licence above that,
and no change to the code without the licensor's permission. [docs/licence.md](./docs/licence.md)
says what that means in plain words. The kit is not open source.
