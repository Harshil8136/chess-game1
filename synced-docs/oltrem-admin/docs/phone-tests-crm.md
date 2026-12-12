---
title: "Phone tests owed: the CRM"
status: living
owner: vendor
last_verified: 2026-12-10
sources: [the CRM records of 4 and 5 December; modules/crm/README.md; modules/quotes/README.md; modules/invoices/README.md]
---

# Phone tests owed: the CRM

> **In plain words.** CRM phone tests still owed. A passed or failed line moves to
> [Phone tests owed](phone-tests.md) with the date.

## Owed

From records ([views](../archive/records/2026-12-05-crm-views-board.md), [record page](../archive/records/2026-12-04-crm-record-page.md), [data](../archive/records/2026-12-04-crm-data-core.md)) and later pushes:

| # | Open | You should see |
|---|---|---|
| P1746 | Product: add 2 price breaks, remove 1, Save | The kept row shows |
| P1747 | Quote, Add from products (with breaks): quantity 5, 20, then type a price | Price drops; typed price stays |
| P1748 | Products without amounts access | No prices or breaks |
| P1749 | Sent quote: Mark as accepted, untick an optional line; another: Mark as declined | Total drops; Declined |
| P1750 | Send to a non-customer | Email says reply with name and PO |
| P1751 | Owner sets line costs; someone else saves | Margin shown; costs kept |
| P1761 | Products: type the first letters of a name, then of a code; then a middle word | First two find it; the middle word does not |
| P1762 | Product page, Client prices: pick a company, enter a price, Set the price; Remove | Listed with the company; gone after Remove |
| P1763 | Quote for that company, Add from products | Line takes the client price, no breaks; another company gets the product price |
| P1764 | Shipment: type a lot, then Edit lot numbers | Slip shows Lot |
| P1765 | Shipment, Certificate of conformance | PDF opens with PO, drawing, lot |
| P1766 | Set the statement and signer; reopen it | Your words show |
| P1806 | Website form answers: Start a draft quote; send an answer | Contact; Quotes Drafts has one, nothing sent |
| P1807 | Quotes off in Features, send an answer | Contact only |
| P1808 | Lead owner set, send an answer | The draft is theirs |
| P1809 | Open an invoice's emailed link 3 times, after 2 minutes | Viewed 3 times |
| P1810 | Open it within 2 minutes of sending | Not counted |
| P1801 | Failed item: Raise a report; Non-conformance chip | Listed |
| P1802 | Close it; Download the report | Chip empty; PDF opens |
| P1803 | Owner: Set the costs | Landed unit cost shows |
| P1804 | Phone: Scan in search | Box filled |
| P1805 | Add an item: Scan by Part | Box filled |
| P1796 | Quote, More, Save as template; New quote | Listed by title; it fills the lines |
| P1797 | Quotes, Templates: Rename, Remove | New title; gone, quotes stay |
| P1798 | Quote: record Customer asked, then Our answer | Who and when; Open questions clears |
| P1799 | Accepted quote (Manufacturing): Job traveler | PDF page per line, empty boxes |
| P1800 | After a template: lists, search, reports | No template shows |
| P1811 | Quote settings: Add a rule (10%, subtotal at least 1000); a quote over 1000 | Volume discount line added at 10% |
| P1812 | Change or remove that discount; add a line | The rule does not come back |
| P1791 | Contacts, More, Export, with more than 1,000 contacts | One file with every contact, head once |
| P1870 | An invoice: Repeat, Every month, next in 2 days | "Repeats every month · next on ...", Change, Stop repeating; listed under Repeating |
| P1871 | Two days later | A new draft, same lines, "Made from invoice No. N"; next date a month on |
| P1872 | Change: Send it by itself, Ends before the next one | The copy is emailed; then the repeat line is gone |
| P1890 | Settings, CRM: Draft follow-ups, 2 days; next day, with an unanswered email of yours | A "Follow up: ..." task; nothing sent |
| P1891 | That contact, Upcoming, Send follow-up | Write opens with address, "Re: ..." and the draft; sent only on Send |
| P1892 | Edit, Send; mark the task Done | It shows under Email; no second task for that thread |
| P1893 | A contact's Email action, field and list cell | Write with To filled (Mail off: mail app) |
| P1894 | A deal with a contact who has email | An Email panel lists their threads |
| P1930 | A company, computer: facts strip, About, middle | One quiet strip ("No activity · + Schedule"); About plain, labels on one line, City, Province / State, Country; Description in Brief |
| P1931 | Middle: Activity, then History, chips Notes and System | Activity lists what people logged; each chip narrows History; a key's line reads its name and API |
| P1932 | Related: a linked deal, its "…" | Count pills; stage and Primary as tags; Unlink in the menu; empty kinds one list, Portal access Invite |
| P1933 | Companies list, open one beside it | "6 of 50" by the arrows; Follow, Log, Deal on top; facts two by two, no box; tab counts |
