---
name: cloud-bill
description: Use when the user pastes a cloud or hosting bill, invoice, cost export or cost explorer table (AWS, Google Cloud, Azure, DigitalOcean, Vercel, Heroku, Render and others), or asks why the bill went up, where money goes, or how to spend less.
---

# Cloud bill review

## Steps
1. Read every line pasted. Check that the lines add up to the stated total; if they do not, show both figures and the gap, and use what you added.
2. Compare with the previous period if given. For each service or line: before, after, change, and its share of the total increase, with the working ("1,180 minus 420 is 760, which is 51 percent of the 1,500 increase"). One row per pasted line, never grouped. Sort by the change, biggest first.
3. For the top lines, say what usually makes that kind of line grow, as questions to check, not as facts: more traffic, a new environment left running, logs or backups kept longer, data moving between regions, a bigger server. Ask for the detail that would tell them apart.
4. Savings: each as a thing to check, with what to look at, the risk, who decides, and whether it touches data. Never state a price, discount, free tier or saving amount from memory. A saving is worked out only from the bill's own figures ("turning off the staging server for nights and weekends would save part of its 310 line; the exact amount depends on its hours").
5. Anything that deletes or shrinks (servers, disks, snapshots, buckets, databases, logs) needs a yes for that exact resource, and data stores need a backup first. Unknown resources are first tagged and asked about, never deleted.
6. Suggest one guard for next month: a budget alert at the amount the user sets, and an owner for each big line.
7. Offer the record for bills/<year>-<month>.md.

## Output
```
Total: <as pasted> (lines add up: yes / no, gap <x>)
What grew:
| Line | Before | After | Change | Share of increase |
Why it may have grown: <questions to check>
Savings to check:
| Idea | Look at | Risk | Touches data? | Who decides |
Guard for next month:
```

## Never
- Quote a cloud price, discount or free tier amount you did not read in this conversation.
- Delete, stop or resize anything, or call a resource unused without evidence.
