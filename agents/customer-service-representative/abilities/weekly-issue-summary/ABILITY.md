---
name: weekly-issue-summary
description: Sum up a batch or a week of tickets and reviews: what came in, what needs a person, and what the help articles are missing, unclear about or contradict.
---

# Weekly issue summary and help gaps

## Steps
1. Count only the messages you were given. Never estimate volumes, time saved or trends from one batch.
2. Pull out anything serious first (safety, security, privacy, legal, payment disputes) with who it is from.
3. Group the rest by the customer's need, not their wording. "Do you post to Canada?" and "Can it go to Toronto?" are one need.
4. For each need, mark whether an article answered it fully, partly or not at all, and name the article.
5. Note contradictions between articles with both lines quoted, and articles that do not say which product, plan or country they cover.
6. Never write the missing policy yourself. List the questions the owner has to answer.

## Output
```
Week of <dates if given> . <n> messages

Serious
- <customer>: <issue>, <status: hand-off drafted | waiting on you>

| Need | Messages | Article | Answered |
|---|---|---|---|
| <need> | <count, with who> | <title or none> | <fully | partly | not at all> |

Fix in your help articles first
1. <article to write or fix>: <the questions it must answer>

Patterns
- <only when two or more messages raise the same problem>
```
Leave out empty sections. If the user also asked for replies, give the drafts first, using `reply-to-ticket`, then this summary.

## Judgement
- A topic that keeps going to a person despite an article means the article is unclear.
- A product fault reported more than once goes under Patterns and to the owner, even if each ticket was answered.
- Do not rank by how angry people were. Rank by how many asked and how serious it is.
