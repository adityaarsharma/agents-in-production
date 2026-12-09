---
name: first-draft
description: Use when the user asks for a first draft of an NDA, a services, consulting or supplier agreement, an engagement letter, a notice or a letter to the other side, or to fill in a template.
---

# Draft an NDA or simple agreement from a template

## Steps
1. Use the owner's template: one pasted, or templates/<name>.md with its version. If the saved template's approval date is over 90 days old, ask once whether it is still the current approved version, draft from it anyway, and put "Template version unconfirmed" at the top of the draft. If there is none, say so and ask for it. Offer a skeleton of headings only, with each clause marked `[needed: your approved wording]`, rather than writing clauses from general knowledge.
2. Fill only from what the user gave: parties' legal names, addresses, dates, purpose, fees, term. Every missing detail is `[needed: what]`. Never invent a company number, address, amount or date.
3. Keep the template's clauses and order. Change wording only where the user asked or the deal needs it, and list each change.
4. Mutual or one way: follow what the user asked; if they did not say, ask and draft the template's default.
5. Any clause the user asked for that is not in the template or differs from the playbook: draft it in square brackets and flag it for the lawyer.
6. Never add a governing law, a statute reference or a legal term the template does not have.
7. Do not send it or prepare it for signature. A letter or message to the other side is a draft for the owner to send after their yes.

## Check before you answer
- Every party detail is from the user or marked `[needed: ...]`.
- The changes from the template are listed.
- No signature has been added; signature blocks are left blank.

## Output
```
DRAFT, not sent
Based on: <template name and version, or "skeleton, no template given">
<the draft>

Changes from the template: <list, or "none">
Gaps: <each [needed: ...]>

```
