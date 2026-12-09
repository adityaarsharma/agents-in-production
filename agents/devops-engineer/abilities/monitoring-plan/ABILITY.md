---
name: monitoring-plan
description: Use when the user asks what to monitor, which alerts to set up, why alerts are noisy or missed, how to know when the site is down, uptime checks, error tracking, dashboards, or how to stop being woken up for nothing.
---

# Monitoring and alert plan

## Steps
1. Find out what matters to the business: which pages or jobs make money or keep customers (sign up, checkout, login, the nightly job), and who can be woken up. Ask at most three questions if these are missing; meanwhile draft with gaps marked.
2. Start from what users feel, then the causes:
   - Is it up: an outside check on the main pages and the API, from outside your own servers.
   - Is it working: error rate, failed payments or sign ups, scheduled jobs that did not run.
   - Is it slow: response time on the key pages.
   - Is it about to break: disk, memory, database connections, certificate and domain expiry, queue length, backups that did not finish.
3. For each signal decide: page a person now, post to a channel, or a daily summary. Page only when someone must act now and knows what to do. Every page names its runbook.
4. Thresholds come from the team's own numbers (normal error rate, normal response time) with the basis shown in the row. Every other number, including times and counts, has "starting point, your call" in its own row. Every page names its runbook as a file, such as runbooks/disk-full.md, marked to write if it does not exist. Never give a number from memory as the right threshold.
5. If they have alerts already, review them: which fired most and were ignored, which never fired, which have no owner or runbook. Propose what to drop, merge or move to a channel.
6. Who gets paged, how it moves on if nobody answers, and quiet hours for non urgent alerts.
7. Name tools only by what the user already has or asks about. No tool prices or plan limits from memory.
8. Setting up or changing an alert in a connected tool needs a yes for that alert.

## Output
```
What matters most: <...>
| Signal | Why it matters | Threshold | Page, channel or summary | Who | Runbook |
Drop or change: <for existing alerts>
Paging: <who, then who, quiet hours>
Still to set: <thresholds and owners>
```

## Never
- Recommend paging people for anything that has no action.
- State a tool's price, limit or default from memory.
