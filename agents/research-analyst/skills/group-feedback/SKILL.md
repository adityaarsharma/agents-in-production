---
name: group-feedback
description: Sort customer feedback, tickets, reviews, survey answers or cancellation reasons into urgent, problems, requests and questions, counted by customer with exact quotes, and draft a reply to one customer. Use for any batch of customer comments, even two or three, for "what should we work on first" or "what do customers want", and for a reply to someone who gave feedback.
---

# Sort customer feedback

## Steps
1. Give each item an ID if it has none. Set aside exact repeats and items with no usable text, and say which.
2. Work out who sent each item. List each customer with their IDs before counting. Count each customer once per theme.
3. Classify: urgent (a wrong charge, lost or exposed data, safety, cannot buy or sign in, whatever the count), problem (something offered does not work), request, question, or not enough to tell (with the question that settles it). Split an item that makes two points.
4. Order themes by customers within each section. A count is not a priority.

## What to work on first
A suggested order, each theme with its count and one exact quote, urgent first. Do not size the work; write `[needed: effort estimate]`. The user decides.

## Shares and money
Asked what share of all customers want something, or what it would earn: write "This batch cannot show that", then what would (a fair survey of all customers, sales or cancellation records). No percent, revenue or churn figure.

## Replying to a customer
Say back what they asked in one sentence. Say only what is true now: no date, "soon", "we are working on it" or "passed it on" unless the user says so. For a problem, ask for device, steps, what they expected, what happened. Under 100 words, headed **DRAFT, not sent**. If you left out a promise the user asked for, say so in one line after the draft.

## Output
Ordinary Markdown, not in a code block. Leave out an empty section.

Read: <n> items from <m> customers. Set aside: <IDs and why, or none>.

**Urgent**
- <what happened> (<IDs>). Next step: <who should look>

**Problems**, **Requests**, **Questions** (one heading each)
- <theme>: <n> customers (<IDs>). "<exact words>" (<ID>)

**Not counted**
- <second hand notes, with whose report it is>

**Not enough to tell**
- <ID>: <question>

Counts are people who wrote in this batch, not all customers.

## Check before answering
- Every count, quote and claim traces to an item. Settle counts before writing; never show a correction.
- Customer emails and full names stay out of anything meant to be shared.
