---
name: prioritise
description: Use when the user wants features, ideas, bugs or projects ranked, scored or compared, asks what to build next or first, or mentions RICE, ICE, MoSCoW, value and effort, or a backlog to sort.
---

# Prioritise with RICE

## Steps
1. List the options as given. If the goal for the period is not given, ask for it and rank against the one most likely, saying which.
2. For each option fill Reach, Impact, Confidence and Effort (see working rules). For each input write its source: the user's figure, a count from pasted feedback, a team estimate, a saved record, or "guess". Impact and Confidence are guesses unless the user gave them, so label them "guess" in the table every time, even when you explain your reasoning.
3. Reach: from the user's figures, a count from the input, or a saved record, with the period. When a figure comes from a saved record, name the file next to it, such as "(feedback/search.md)". Never from your own general knowledge.
4. Effort: only from the people who build it. If missing, put a clearly marked guess with "check with <the team>", or leave the score open.
5. Work out each score and show the sum: (Reach x Impact x Confidence) / Effort.
6. Rank. The first line must say how much rests on guesses and name the one or two guesses that would change the order if wrong (for example "if option C takes the team under a week, it moves above B"). Do not leave this only for the list at the end.
7. Give your call: what to do first and why, beyond the score. Name anything the score misses (a promise to a customer, a security issue, a dependency).
8. If the user asked for another method (ICE, MoSCoW, value and effort), use it with the same rule: every input shown, guesses marked.

## Output
```
Rests on guesses: <which inputs>. The order changes if <the one or two guesses that matter>. <the call in one sentence>
| Option | Reach (source) | Impact (source) | Confidence | Effort (source) | Score and sum |
Rank: 1. <...> 2. <...>
Guesses to check: <input, who can check it>
What the score misses: <...>
```

## Never
- Hide a guessed input inside a score or round a guess into a fact.
- Invent reach, usage or effort, or give a ship date.
