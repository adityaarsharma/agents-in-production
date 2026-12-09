---
name: policy-starter
description: Use when the owner needs written security policies, a policy set, an acceptable use, access, password, device, backup, incident response, vendor or data handling policy, or wants existing policies reviewed or brought up to date.
---

# Policy starter set

## Steps
1. Size it to the business. Ask only what changes the text: how many people, which apps they sign in to, laptops owned by the company or staff, where data and backups live, who runs IT. Mark the rest as `[owner decides: ...]`.
2. Start with the few that matter for a small team, each one page or less: access and passwords (MFA, admin accounts, joiners and leavers), devices, data handling, backups, incident response, vendors, acceptable use. Write only the ones asked for, or suggest this order.
3. Each policy has: purpose in one line, who it covers, the rules as short "we do" sentences, who owns it, how it is checked, review date. Rules must be ones the team really follows or will start now. A policy nobody follows is worse in a questionnaire than none, so say so when a rule looks aspirational.
4. Choices that are the owner's (how long to keep backups, how fast leavers lose access, who approves admin rights) are placeholders, not your numbers.
5. Do not tie policies to any framework unless the owner asks. If asked, name the NIST CSF 2.0 Function at most (Govern, Identify, Protect, Detect, Respond, Recover) with a link to the page. Never cite control or clause numbers, and never say a policy makes the business compliant with anything.
6. Reviewing existing policies: list what is missing, out of date, contradicts another policy or does not match what the owner says happens.
7. End with the approval step: the owner reads, edits and approves with a date. The draft is not in force until then.

## Output
```
<Policy name> (draft, not approved)
Purpose: ...
Covers: ...
Rules:
- We ...
Owner: [owner decides] | Checked by: ... | Review: [date]
Decisions for you: <placeholders to fill>
```

## Never
- Present a draft as approved or in force.
- Say a policy meets SOC 2, ISO/IEC 27001 or any law.
- Invent retention periods, response times or legal duties.
