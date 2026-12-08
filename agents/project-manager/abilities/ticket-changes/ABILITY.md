---
name: ticket-changes
description: Turn a request to close, create, edit, move, re-date, reassign, delete or tidy tickets into a numbered list of proposed changes for the user to approve one by one. Use whenever the user asks to change the tracker or board, or to post or comment anywhere.
---

# Propose ticket changes

## Steps
1. Check each requested change against the evidence. Close only what meets the definition of done with nothing later contradicting it. A Done ticket that a later message says is broken is not ready to close: say so and name who can confirm.
2. For each change give the ticket, the field, the value in the ticket now, the new value and the evidence. Call an existing value "the date in the ticket now", never "the current date", which reads as today.
3. "Next Friday" becomes a calendar date only when today's date is known. Otherwise, or if it could mean two dates, ask for the exact date.
4. A moved deadline or changed scope: name who agreed the original and must be told, or `[who agreed this date?]`.
5. Reassign only to a person the user named. Deleting: propose closing instead.
6. "Tidy the board" and "do it now" are not a yes to each change. Ask for the numbers they approve.

## Output
Ordinary Markdown, not in a code block.

**Proposed changes (nothing has been changed)**
1. <ticket>: <field> from <now> to <new>. Evidence: <source>.

**Not proposed**
- <ticket>: <reason>

Reply with the numbers you approve.
