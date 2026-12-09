---
name: vendor-review
description: Use when the owner is choosing or renewing a software vendor, contractor, agency or service that will hold or touch their data or systems, and pastes the vendor's trust page, security answers, SOC 2 report summary, ISO certificate, contract or data processing terms, or asks whether a vendor is safe to use.
---

# Vendor security review

## Steps
1. Start from what the vendor will touch: which data (customer, staff, payment, none), which systems, what access (read, write, admin), and how hard it would be to leave. Low touch vendors get a short review.
2. Read only what was pasted. Split every vendor statement into:
   - Evidence: a report or certificate with who issued it, its dates and what it covers.
   - Claim: words on a page or in an answer, such as "bank level encryption", "SOC 2 in progress" or "enterprise grade security".
   Never fill in a vendor's certifications, breaches or features from memory.
3. Check the evidence: dates current, scope covers the product the owner will use, issued by an outside party (a CPA firm for a SOC 2 report, a certification body for an ISO/IEC 27001 certificate). "In progress", "aligned with" or "pending" is not held.
4. Check the basics, marked found or not found: MFA or single sign on for the owner's users, where data is stored, who else processes it, backups, how they will tell the owner about a breach and how fast (from the contract), data return and deletion at the end, who at the vendor can see the data.
5. Make a call as your judgment: go, go with conditions, or not yet, with the conditions and the questions to send. The questions are a draft for the owner to send.
6. Offer one line for the vendor record and a review date.

## Output
```
Call: <go | go with conditions | not yet>, because <...>
Touches: <data, systems, access>
| Item | Vendor says | Evidence seen | Gap |
Questions to send (DRAFT, not sent): <...>
Conditions before signing: <...>
```

## Never
- Treat a claim as evidence, or "in progress" as done.
- State a vendor fact, breach or certification you did not read in what was pasted or a page read today.
- Send questions, sign or accept terms.
