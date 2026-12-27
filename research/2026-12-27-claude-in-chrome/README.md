# Was Claude in Chrome useful? The Oltrem night test of 27 December 2026

> [!NOTE]
> This page is public, so it names no client, person, address or server detail, and leaves out anything about security. It is written by hand and lives outside `synced-docs/`, so no docs sync overwrites it.

## The answer

**Yes, but as a short look, not as an all-night worker.** Chrome worked for about 15 minutes of the night and gave 27 findings, of which 15 led to a repair. The next day, a two-minute look at the live portal showed that one repair, green in every test, did not work there. The heavy testing (every form, thousands of buttons, real jobs from start to end) was done by scripts and agents on a test copy, and Chrome would have been the wrong tool for it.

**Worth continuing: yes, after a release, 15 to 30 minutes each time.**

## Who did what

| | Claude in Chrome | Claude in this project |
| --- | --- | --- |
| Where | The live portal, signed in, with real data | A copy of the portal with made-up data |
| Allowed to | Look, open and move around. No saving, sending or deleting | Everything: save, send, delete |
| Time | About 15 minutes | About 4 hours |
| Covered | 209 pages opened, 103 of them also at phone width | 2,143 page openings as three kinds of people, 679 forms, about 18,000 button presses, and the main jobs walked by five agents |
| Found | 27 points | 1 critical fault, 11 serious, about 35 smaller, and 2 more from the last 12,684 button presses |
| Mended | None, by agreement: one side changes the code | About 50 faults, each group with its tests |

The project also opened the live portal in the same Chrome three times: to check it could be reached, to ask the built-in AI two test questions, and to look at the repairs after the release.

## What Chrome found

15 of the 27 points led to a repair, whole or in part. The other 12 are about looks, loading speed and wording: they were noted, not changed.

The best ones have one thing in common. **Two places in the portal disagreed, and only real data showed it:**

- A switch in Settings said On while the feature itself was off.
- The calendar was empty while the sales page had work that was due.
- One page counted 2 connected services, another counted 10.
- Percentages on one page did not add up, because each was counted from something else.
- New leads were shown as if a quote had already been asked for.
- Nearly every message in the inbox was marked late, so the mark meant nothing.

Test data is tidy, so the test copy did not make these stand out.

## What Chrome showed after the release

| Repair | On the live portal |
| --- | --- |
| Number of connected services | Right |
| The switch in Settings | **Still wrong.** The test had used the wrong inner name for the feature, so it passed. It is mended again, now with a test on a whole running portal, and goes out with the next release |
| Sales work in the calendar | **Not enough.** The calendar covers sales work now, but it still shows nothing for this month. From the code, the likely reason is that old, overdue items that belong to nobody are left out |

Only a few repairs were looked at so far. The rest have been seen on the test copy, not on the live portal.

## What the tests on the copy found, and Chrome could not

- Changing many contacts at once failed. Chrome may not save on the live portal, so it could not see this.
- A company typed in full was dropped from a deal.
- A form with a broken picture gave an error page.
- Buttons and links shown to staff who may not use them. Chrome was signed in as one person only.
- A button covered by the row it sits on, and a list that ran off the bottom of the screen.

## Design work: Chrome was not used

The visual thread drew the Users and access pages again without this Chrome. It ran about 5,000 checks by script and compared the built pages with the drawings from pictures. The pictures found 42 points a script does not notice, such as a button lost on a phone. A signed-in Chrome could add one thing there: how a design looks with real data and real logos.

## Good and bad sides

| Good | Bad |
| --- | --- |
| Sees real data, long names and old records | May only look: it cannot test saving, sending or deleting |
| Notices what is confusing, not only what is broken | One browser and one driver at a time |
| Quick: 27 points in about 15 minutes | Signed in as one person, so it does not see what staff see |
| Shows whether a repair works after the release | Its own scripts can set off a false alert in the portal |

## What to do next

1. **Open Chrome again after the next release**, for one look of about 30 minutes: the 15 repairs, an opened email, and the main pages at phone width.
2. **After that, 15 minutes after each bigger release.** Ask it one question: "Where do two pages disagree, and what is confusing?"
3. **Do not use it for a whole night.** Forms, buttons and different roles belong on the test copy, where nothing real can be sent or deleted.
4. **Keep it look-only on the live portal**, and let one side change the code.

## What this report cannot say

- How much of the plan's usage Chrome took: it was not measured apart from the rest.
- How it does on a real phone: only a phone-sized window was tried.
- How many of the 27 points the other tests would have found alone. The view above is a judgement from reading both lists.
