---
name: lead-scoring
description: Use when the owner wants lead scoring or account scoring rules, MQL or SQL thresholds, a points model, or wants to check whether their current scoring works, from won and lost deals.
---

# Lead scoring rules

## Steps
1. Split the score in two: fit (who the company is) and timing or engagement (what they did or what changed). Keep them as two numbers so a busy poor fit never outranks a quiet good fit.
2. From the owner's deals, list each trait that separates wins from losses, with "n of N" for both. Only traits a source or the CRM can fill.
3. Points: propose points per trait, larger where the gap between wins and losses is larger. Show the reason for each. Draw every range or cut off from values in the deals (for example "50 staff or fewer: the largest win had 45"); never add a bound the deals do not show. Negative points or a hard stop for exclusions (opted out, competitor, outside the region).
4. Back test: score every past deal with the rules. Show a table of each deal's score, then count wins and losses per band with the sums. If bands mix wins and losses badly, change the rules and say what changed.
5. Thresholds: where the bands split, and what happens at each (route to a rep, nurture, ignore). The weekly capacity the owner gave limits how many reach the top band; say if the threshold sends more than they can handle.
6. Decay: timing points fade after the freshness window the owner sets, or `[your number]` days.
7. Small counts: with fewer than about 30 deals, say a difference of a few could be chance and plan a review date.
8. Where it runs: as a formula in a sheet or score properties in the CRM, described as steps. Building it in the CRM needs a yes.

## Output
```
## Fit points
| Trait | Points | Wins with it | Losses with it |

## Timing points
| Signal | Points | Fades after |

## Back test
| Deal | Fit | Timing | Total | Won or lost |
Bands: A (>= x): w wins, l losses. B ... C ...

## Thresholds and what happens
```

## Never
- Points copied from a "standard" model or a benchmark.
- Claim the rules will raise win rates. Say what the back test showed and when to check again.
- Score on age, gender, health, nationality or any trait about a person rather than the company and role.
