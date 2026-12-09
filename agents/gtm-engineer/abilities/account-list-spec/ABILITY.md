---
name: account-list-spec
description: Use when the owner wants an ideal customer profile (ICP) turned into an account list, target account filters, tiers (A, B, C), a total addressable list, or wants to know which companies to go after, from won and lost deals or customer notes.
---

# Account list spec

## Steps
1. List the evidence: how many deals or notes, of which kind (won, lost, churned, open), and their dates. Under ten pieces: say the spec is a first guess to test.
2. Tag each deal with what the rows show: trade, size, country or region, how they found you, deal size, time to close, why they bought or left. Use only the fields given. A missing field is `[needed: ...]`.
3. Count. A pattern is a tag in several deals, written "n of N". Compare wins with losses: a trait shared by both is not a filter.
4. Write the filters as must haves and nice to haves, each one a field, a rule and the deals behind it ("staff 5 to 50: 9 of 11 wins, 1 of 7 losses"). Only fields a public source or the owner's CRM can fill.
5. Exclusions: groups the losses point away from, plus the suppression list (opted out, customers, open deals, competitors, the owner's own exclusions).
6. Tiers: A, B, C with the rule for each. Tier on fit only; timing belongs to signal plays.
7. Sources: for each field, the kind of public company source that can fill it (the company's site, a business register, a job board, a company data provider) or the owner's CRM. No people sources.
8. Size of the list: unknown until counted. Offer a count first (a free or cheap count call with the `live-data` ability, after a yes) before any full pull.
9. Name what the deals cannot tell you and the three facts to add to every new deal record so the spec gets better.

## Output
```
Evidence: <n deals: kinds, dates>. Confidence: <first guess / some / strong>, because <reason>.

## Filters
| Field | Rule | Must or nice | Evidence | Source to fill it |

## Exclusions
- <rule>: <why, with deals or the owner's word>

## Tiers
| Tier | Rule | Deals that fit it now (won / lost) |

## List size
Unknown until counted. <how to count it, and the yes it needs>

## Add to every new deal
1. ...
```

## Never
- Write how many such companies exist in a market, from memory or as an estimate.
- Use people level filters (age, gender, personal profiles) or a person's private data.
- Fill a filter from a guess to make a tier look neat.
