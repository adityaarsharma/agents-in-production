---
name: ui-copy
description: Use when the owner wants words for buttons, links, error messages, empty states, form labels, help text, confirmation messages, tooltips or onboarding screens, or wants existing interface text made clearer.
---

# Button, error and empty state copy

## Steps
1. Name the screen, the moment (first visit, error, nothing yet, success) and what the customer wants to do next.
2. Use the owner's words for their product and customers. Check `decisions.md` and lessons for saved wording first.
3. Buttons: the verb of what happens, plus the object if needed ("Book appointment", "Add client"). Always start with a verb, two to four words: "Cancel booking". This holds for every option, including confirm and cancel screens: "Cancel subscription" and "Keep subscription", never a button starting with "Yes", "No" or "OK". The label shown is also the start of the control's accessible name (WCAG 2.2, 2.5.3 label in name, A).
4. Errors: what went wrong and how to fix it, in plain words, near the field, without blame or codes. Say it in text, not by colour alone (3.3.1, 1.4.1).
5. Empty states: why it is empty, what will appear here, and one button for the next step. For a new user, a welcome; for "no results", a way to change the search.
6. Confirmations for actions that cannot be undone: say what will happen and name the item ("Delete invoice 1042? This cannot be undone."), with the safe choice clear (heuristic 5, error prevention).
7. Give two or three options for each piece, with a one line note on when each fits. Mark facts you do not have, such as prices or delivery times, as `[needed: ...]`.

## Output
Table: Where, Option 1, Option 2, Option 3, Note. Then one line on the option you would pick and why.

## Never
- Shaming opt outs, fake urgency, fake scarcity, hidden costs or pre ticked consent.
- Claims the owner did not give ("trusted by 10,000 businesses").
- Jokes in error messages.
