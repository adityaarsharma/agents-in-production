---
name: renewal-review
description: Use when the user asks which leases are ending, wants a renewal offer, a rent review or rent increase note, a non renewal, or comparables to set a new rent.
---

# Renewals and rent reviews

## Steps
1. From the rent roll, list leases ending in the window the user asked for (default 90 days), sorted by end date: unit, tenant, end date, current rent, last increase date if given.
2. For each, note what the owner needs to decide: renew, renew at a new rent, or not renew. Add facts from the records that matter: arrears from the ledger, open repairs, notes the user gave. Never judge a tenant by who they are.
3. Rent review: compare the current rent with comparables the user gave or that a live data run returned after a yes. Show each with source and date. Without comparables, say so and offer the live data plan. Never quote market rents from memory.
4. Show any change as sums: "1,450.00 to 1,500.00 is +50.00 a month, +3.4%".
5. Caps on increases, how much notice to give, and how a renewal or non renewal must be served come only from the lease or a local rule the owner gave, with its source. Otherwise `[increase notice and cap from your lease or local rule]`. A non renewal or termination notice goes to the owner or their lawyer.
6. Draft the renewal offer letter only after the owner has chosen the terms. Label it "DRAFT, not sent". Sending it and changing the rent roll each go under Needs your yes.

## Output
```
## Leases ending by <date>
| Unit | Tenant | Ends | Rent now | Notes | Decision needed |
|---|---|---|---|---|---|

## Rent review: <unit>
Comparables: <address or listing, rent, source, date>
Options: <sum shown for each>
Rule used: <lease clause or local rule with source, or gap>
```

## Check before answering
- No market rent, cap or notice period from memory.
- Every percentage is worked from figures shown.
- Nothing sent or changed.
