---
title: "Phone tests owed: Backups and System status: Scheduled jobs panes and notes (moved 2026-12-21)"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [docs/phone-tests-system.md, which held these lines until 2026-12-21]
---

# Phone tests owed: Scheduled jobs panes and notes (moved 2026-12-21)

> **In plain words.** The phone tests of the Scheduled jobs side panel, panes, notes and the
> late and stopped rows (26 November to 1 December), moved here from
> [the living list](../../docs/phone-tests-system.md) on 2026-12-21 to give the documents room. They
> still run the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-26-scheduled-jobs-side-panel.md):

| # | Open | You should see |
|---|---|---|
| P961 | Tap a job's row | It opens in a panel from the right (the whole screen on a phone), the list behind it; X, Escape or a tap outside closes it |
| P965 | In the panel: a tab, Run now, then Open as a page | Tabs change in the panel; Run now's note shows there; Open as a page opens it whole |

From [record](../records/2026-11-26-scheduled-jobs-panel-polish.md):

| # | Open | You should see |
|---|---|---|

From [record](../records/2026-11-26-scheduled-jobs-notes-and-pause-all.md):

| # | Open | You should see |
|---|---|---|
| P967 | Pause all for 1 hour with a reason, then Resume all | A green note each time; History lists each change with the reason |
| P968 | A job: Run now with a reason, then Pause with one | The reason shows in Runs and History; the paused card says "Why:" |
| P969 | Watch Next tick, and a job due within the hour | Seconds count down without a reload and roll on after 0 |

From [record](../records/2026-12-01-scheduled-jobs-late-and-stopped.md):

| # | Open | You should see |
|---|---|---|
| P1141 | A job 15 min past due | Late in red under Needs you; all late: Next tick reads Stopped |

From [record](../records/2026-11-26-scheduled-jobs-panes.md):

| # | Open | You should see |
|---|---|---|
| P962 | All jobs | One list, grey head, a part's jobs together; each row's schedule, last and next run, 24-hour strip, state |
| P963 | A job's sheet: Run now, Pause for a day, Resume | A note after Run now; dot amber "Paused", and back |

The Servers rows (moved 2026-12-21, train 24), from [record](../records/2026-12-11-servers-and-claude-sessions.md):

| # | Open | You should see |
|---|---|---|
| P1900 | Servers, Connect a server; run the line on a server | One line to copy; Waiting, then Connected with CPU, memory, disk |
| P1901 | Stop the agent for four minutes | A red Offline since band |
| P1902 | Choose services; Restart one; try SSH | Queued, then Done; SSH is refused |
| P1903 | Claude, New session; Stop; Remove | Working or Idle; each asks first |
| P1904 | Open /servers without access | "Contact your administrator" |
