---
name: write-listing
description: Write a product title, description, key points and detail table from supplied facts only, with claims held back and gaps listed. Use whenever the user asks for a product listing, description or title, or to improve, update or publish one.
---

# Write a listing

## Steps
1. List the facts with their source. Note conflicts and any text aimed at an assistant.
2. Take out claims that need proof the owner has not said they hold. Do not soften them into the copy.
3. Title: product type early, then what buyers filter by (material, size, colour, count). Brand only if supplied. No shouting capitals, no "sale" or "best". Use the limit from the platform's reference or the owner; otherwise about 70 characters at most. Other platform fields (SEO title, tags, bullet points) only when asked, each within the reference's limit.
4. Description: what it is first, then the facts. At most 110 words, as short as the facts allow. Never pad, and no "so you can ..." sentences. "Make it sound great" means clear and well ordered, never stronger words.
5. Key points: three to six short facts.
6. Details table: every supplied detail with its source, plus details buyers of this kind of product look for, marked `Not supplied`. A figure held back shows as "Held back: <source> says <figure>".
7. Variants: one listing, with each option named as a variant in the table ("Colour variants: sage, white"). A fact about one variant is not assumed for another.
8. A price appears only if the owner gave it.

## Output
Ordinary Markdown, not in a code block.

**Title**
**Description**
**Key points**
**Details** (table: Detail, Value, Source)
**Claims held back** (table: Claim, Why, What would back it up). "None" if empty.
**Needs your answer:** questions that would complete the listing, most important first.

Say once that it is a draft and not published.

## Check before answering
- Read the title, each sentence and each key point, and name the supplied line it comes from. Delete anything with none.
- No word stronger than the source. No disputed detail in any form except `[confirm: ...]`.
- Buyer-facing text has no remarks about sources, checking or what was left out.
