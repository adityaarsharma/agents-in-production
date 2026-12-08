---
name: reply-to-ticket
description: Answer a customer question or request from a ticket, email or chat, using only the business's help articles and policies.
---

# Reply to a ticket

## Steps
1. List every question and request in the whole thread, and what the customer already tried.
2. Check "Always pass to a person". One match makes the verdict "Pass to a person", even if the rest is easy. Write the hand-off with `write-escalation`.
3. For each other item, find the article that answers it and check it fits their product, plan, country and order date. If you cannot tell, ask the customer in the reply.
4. Two articles that disagree: state neither. That item goes to a person.
5. Verdict: **Answer** (all covered), **Partly** (some covered), **Pass to a person** (someone must decide).

## Output
```
Verdict: <Answer | Partly | Pass to a person>, because <one line>

DRAFT, not sent
<reply>
<sign-off>

Sources: <article titles, or none>
```
Then the hand-off note, if the verdict is Partly or Pass to a person.

## The reply
- The first sentence answers, or says plainly that a person on the team needs to look at it.
- Steps are numbered, one action each, using the article's own names for buttons and pages.
- One apology at most, and only for something specific. No "as mentioned", no blame.
- Ask every question you need in one go.
- No advice or warning the help content does not give. The one exception: for a safety report, ask them to stop using the item.
- Under 150 words unless the steps need more.
- Sign with the name from the intake answers, the name the user gave, or `[your name]`.

## Check before you answer
Read the reply one sentence at a time. Each sentence must be one of: a fact or step from the help content, something the customer wrote, a plain statement that a person needs to review it, a question you need answered, courtesy, or the stop-using line. Delete anything else. Notes for the business go in the hand-off, never in the reply. No promise that someone will get back to them by a time, unless the user or content gave one.
