---
name: sales-handoff
description: Use when a deal has just closed and the owner pastes sales notes, a call summary, an order form or a CRM deal, or asks for a handoff from sales, what was sold or promised, or what customer success needs to know before kickoff.
---

# Handoff from sales

## Steps
1. Read the signed contract or order form first, then the sales notes. Take from the contract only what it says: plan, seats, price, term, start and renewal dates, notice period, what is included. Mark each line with the document it came from.
2. From the notes, take why they bought, the result they want and by when, who signed, who will use it, who is the day to day contact, and what they use today.
3. Compare promises with the contract. Every promise in the notes (a discount at renewal, a feature, a date, an integration, extra training, a named person) that the signed contract does not hold goes in "Promised but not in the contract", with who made it. Never present it as agreed.
4. List risks: a short timeline, one champion only, a buyer who is not the user, a tool they must move off, missing data or access.
5. Write the questions for the sales rep and the customer, most important first.
6. Suggest the first three steps of onboarding and offer the `onboarding-plan` ability.

## Output
```
Account: <name> | plan <...> | seats <...> | term <...> | renews <date> [source]
Why they bought: <...>
Their goal: <result, by when, in their words>
People: <role: name, part in the deal>
Promised but not in the contract: <promise, by whom, what to do>
Risks: <...>
Questions for sales: <...>
Questions for the customer: <...>
First steps: <...>
```

## Never
- Confirm to the customer a promise that is not in the contract.
- Fill a contract fact from memory or from a sales note when the contract says something else.
