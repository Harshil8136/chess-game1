---
title: "The upload tray, uploads in parts, and the Trash meter"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# The upload tray, uploads in parts, and the Trash meter

**Changed.** Files' uploads show in a tray on every page (frame.js), with each file's bar, speed,
time left, the fix for a refusal, Retry, Cancel, a kept list and automatic retries. A file over
20 MB goes in 10 MiB parts into the portal's own bucket, so files past Cloudflare's 100 MB request
limit go up (to 5 GB). The Trash says what it holds and when it empties, with Empty trash now; an
Owner's Check storage compares the bucket with the rows.
**Why.** The owner saw nothing while an upload ran: the old panel was a toast, removed six seconds
after the page opened, so an upload started later had nowhere to show. He picked "split into
parts" over a new R2 key; he asked about "ghost files" (the live bucket's 9 objects all had rows:
1 live, 8 in the Trash for their 30 days).

| | Before | After |
|---|---|---|
| While uploading | nothing, or a panel gone after 6 s | a tray on every page, one line a file |
| Leaving the page | the upload went on unseen | it goes on, tray in view; closing the tab asks |
| A refusal | a red line in a toast | warning colour, the reason and the fix, Retry |
| A dropped connection | the file failed | parts and files tried again by themselves |
| Over 100 MB | refused at Cloudflare's edge | parts, own bucket, up to the Owner's limit |

```mermaid
flowchart LR
  P[pick, drop or paste] --> T[tray: Waiting]
  T -->|20 MB or less| S[POST /uploads]
  T -->|over 20 MB| A[start] --> B[3 parts at a time, each retried] --> F[finish: real size, type, rooms]
  S & F --> D[Uploaded, Show file location]
  S & F -->|refused| W[warning: why and the fix, Retry]
```

**Checked.** See the commit message for `pnpm verify`; the tray in Chromium at 390 and 1440 px,
light and dark, against stand-in answers (a refusal, a held file, a slow file, Cancel all; a 25 MB
file in three parts with one part answered 503 and sent again); phone tests P1690-P1695. Not
checked: a real upload past 100 MB on the live portal, and Safari's screen wake lock.
