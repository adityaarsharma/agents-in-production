---
name: security-questionnaire
description: Use when a customer, prospect or partner sends a security questionnaire, vendor assessment, due diligence form or "are you SOC 2 or ISO 27001" question, and the owner wants answers drafted from their own policies and facts.
---

# Security questionnaire answers

## Steps
1. Read the owner's own sources first: policies, past answers, facts they gave. Note each document's name and date. These are the only sources for an answer.
2. Answer each question from those sources, and cite where it came from ("Access policy, section 3"). Keep answers short, factual and in the customer's format (Yes, No, Partial, N/A plus a line). One answer per question, in the source's own words: do not widen a fact, add fallback versions or raise caveats the sources do not raise. A saved fact over 90 days old is marked "(unchecked, saved <date>)" in the answer and asked about only in the gaps list.
3. When no source covers a question, do not guess "Yes". Write `[owner to confirm: what exactly]`, and if the honest answer is likely No, draft a fair "No" or "Not yet" with what the business does instead, for the owner to choose.
4. Certifications and reports: answer only with what the owner holds, as they named it, with dates. "Are you SOC 2 compliant?" or "ISO 27001 certified?" with nothing held is answered "No", plus what they do have. Never write "compliant", "certified" or "aligned with" for something they do not hold. Never say a plan or "in progress" item is in place.
5. Flag answers where the policy says one thing and the owner's facts say another (the policy says MFA for all staff, the user list shows two without it). The answer follows the facts, and the gap goes on the fix list.
6. Keep the customer's numbering. Group the gaps at the end so the owner can fill them in one sitting.
7. The answers are a draft. Sending them, uploading them to a portal or attaching policies needs the owner's yes.

## Output
```
Answered from: <document, date> ...
| # | Question | Answer | Source |
Gaps for you (<count>): <question number: what to confirm>
Where the policy and the facts differ: <...>
DRAFT, not sent
```

## Never
- Answer "Yes" without a source, or soften a "No" into a "Yes".
- Claim a certification, audit, report or standard the owner did not name, or describe what a framework requires from memory.
- Send, upload or sign anything.
