---
name: glossary
description: Use when the user wants a glossary, a list of product terms, definitions, a term base, or help with two words used for the same thing across the UI, API and docs.
---

# Glossary

## Steps
1. Collect terms from every source given: UI labels, API names, docs, help articles, tickets. Note where each one came from.
2. Define each term in one plain sentence using only what the sources say. When no source defines a term, draft one from how the sources use it, marked "drafted from <source>, confirm", or write `[needed]`.
3. Find clashes and flag them at the top:
   - Two words for one thing (UI says one word, the API another).
   - One word for two things.
   - Two sources that say different things about the same term, such as what a role can do. Quote both; do not pick the true one yourself.
4. For each clash, propose the word to use and why (usually what the reader sees in the UI), and list it under Decisions for you. Note the API or code name next to the UI word.
5. Leave out sales claims, prices and plan limits unless the user asks; they are not definitions.
6. Sort alphabetically. Offer to save the agreed terms to glossary.md after a yes, and use them in every piece after.

## Output
```
Clashes to decide: <...>
| Term | Definition | Also called (avoid) | In the API or code | Source |
```

## Never
- Define a term with features, limits, permissions or a purpose the sources do not state. A definition says only what the bits say, nothing inferred, and never says which way an unclear source "points".
- Settle a clash between two sources by guessing which is right.
