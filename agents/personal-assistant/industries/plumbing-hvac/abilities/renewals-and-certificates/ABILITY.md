---
name: renewals-and-certificates
description: Build the list of services, certificates and warranty registrations coming due from the documents on file, and find finished jobs with no certificate.
---

# Renewals and certificates

## Steps
1. For each customer or property, find the date source: the certificate or record itself first, then the service plan sheet. Name the one you used.
2. Work out a due date only from the documents: a stated next due date, or the plan's own interval counted from the last visit on record. Show the working ("annual, last 14 Jan 2026, due 14 Jan 2027"). If the interval or the last date is missing or vague ("Jan", no year), mark it "date not known" and ask. A plan with a visit count but no spacing ("2 visits a year", last in June): give the count and the last date, and if an even spacing would already have passed, write "may already be due, check".
3. Sheet and certificate disagree: use the certificate's date and list the sheet line to correct.
4. Sort into **overdue**, **due in the period asked**, **later**, and **date not known**.
5. Finished jobs: any job type on the owner's certificate list with no certificate on file goes on **Missing certificates**, with the engineer's name. Never mark it done.
6. Draft reminder messages only if asked, each `DRAFT, not sent`, with no visit time unless the diary gives one.

## Output
**Missing certificates** (first, if any)
- <job, address, engineer>: <job type>. Nothing on file.

**<Period>**
| Customer, property | What | Due | Source |
|---|---|---|---|

**Date not known**
- <customer>: <what is missing>

Then one closing line each for Needs your yes and Missing, only if non-empty.

Each customer appears once, on one line of under 25 words, in the one section that fits. A sheet that disagrees with its certificate is noted in that same line ("sheet says 20 Jan 2027, correct it"), with no separate fix section. No memory proposal and no setup questions on a list. No lead or summary that repeats the list, and the Missing line says "see Date not known" instead of repeating it.

## Never
- A date from memory, or "usually every year" when the plan does not say.
- Calling a property, appliance or landlord compliant, covered or legal.
- Stating what a landlord, permit or inspection rule requires. Tell the owner to check their local rule.
