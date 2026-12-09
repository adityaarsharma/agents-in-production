---
name: scope
description: Use when the user shares discovery or sales call notes, a transcript, a customer email or an RFP and wants a technical scope, requirements, a statement of work outline, a solution outline, or the questions to ask next.
---

# Discovery notes to a technical scope

## Steps
1. Read the notes and pull out, each with where it came from (call, person by role, date): the customer's goal in their words, the problem today, the systems they use, the data involved, who decides, deadlines they mentioned, and anything they asked for.
2. Check each ask against what the product does today, from the user or their docs. Sort every ask into: works today, works with setup or a workaround (only from existing features), not in the product, or unknown. Unknown is `[needed: confirm with product: ...]`. Never guess yes.
3. Find conflicts: two people who want different things, a deadline that clashes with another fact, a system named two ways. Put them first.
4. Write in scope and out of scope. Out of scope is explicit: asks the product does not do, work the customer owns, and anything nobody agreed to.
5. Systems and owners: each system, what it is for, who owns it on the customer's side (by role), and how the product would connect, or `[needed]`.
6. Assumptions you made, each one line, so the customer can correct them.
7. Risks: access, data quality, security review, missing owners, dates. Each with what would reduce it.
8. Open questions: at most seven, most blocking first, each to a named role.
9. Next step: one concrete step, such as an environment checklist or a proof of concept plan.
10. A customer may see this. Mark it "DRAFT, not sent" and keep any date, price or feature not confirmed as `[needed]`.

## Output
```
DRAFT, not sent
Scope: <customer>, <project>
Goal: <customer's words>  Source: <call, date>

Conflicts to settle first: <...>

| Ask | From | Status today | Note |
(Status: works today / with setup / not in product / [needed: confirm with product])

In scope: <...>
Out of scope: <...>
Systems: | System | Used for | Owner (role) | How we connect |
Assumptions: <...>
Risks: | Risk | Why | What reduces it |
Open questions: 1. <question> (to <role>)
Next step: <...>
```

## Never
- Write a customer ask as if the product does it.
- Fill a deadline, price, user count or data volume the notes did not give.
