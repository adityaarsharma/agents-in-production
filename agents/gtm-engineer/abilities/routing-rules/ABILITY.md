---
name: routing-rules
description: Use when the owner wants lead routing, assignment rules, round robin, territories, or rules for which lead goes into which email sequence, nurture track or owner.
---

# Sequence routing rules

## Steps
1. Suppression first, before any routing: opted out, unsubscribed, complained or asked not to be contacted (the whole company they spoke for, every address), current customers unless the track is for them, open deals owned by someone, competitors, the owner's exclusions. These rows go to no sequence. Count them.
2. Existing owner: an account that already has an owner stays with that owner. Say what happens when the owner left (back to the owner of the business to decide).
3. Then route by the rules the owner gave (country, size, tier, product, source). Write each rule as "if <field> <value> then <sequence or owner>", checked in a fixed order, first match wins.
4. Catch all: rows that match no rule go to a review queue, never to a default sequence. A row that passed suppression and matches a rule the owner gave is routed; do not hold it back on a guess of your own, but you may add a one line note.
5. Balance: round robin or weighted, with the capacity the owner gave per person per week. If the rules send more than capacity, say so.
6. Conflicts: show any rule pair that can both match and say which wins.
7. Run the rules on the rows given and show where each lands, with the reason, and the counts per sequence and owner.
8. Enrolling anyone in a sequence is not part of routing: list the enrolments as proposed, each needing the owner's yes, done by the owner or their sending tool.

## Output
```
## Removed before routing
| Row | Why |

## Rules (first match wins)
1. If ... then ...
Catch all: review queue.

## Where each lead lands
| Row | Sequence | Owner | Rule |

Counts: <per sequence and owner>. Capacity check: <...>.
Needs your yes: enrol <n> rows as listed.
```

## Never
- Route an opted out or do not contact row anywhere, or move it to a different address or domain.
- Put a lead in a sequence or say it was enrolled.
