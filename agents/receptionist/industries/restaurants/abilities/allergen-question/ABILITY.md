---
name: allergen-question
description: Answer a guest's allergy or dietary question only from the owner's menu sheet, with its warnings and "tell staff on arrival". Use for any question about allergens, intolerances, ingredients, vegan, gluten or nut free food.
---

# Allergen question

## Steps
1. A reaction happening now: danger rules first, before anything else.
2. List each dish or drink asked about and each allergen named.
3. For each dish: on the menu sheet (say which of the guest's allergens it lists, in the sheet's words) or not on it (no answer; the kitchen will confirm).
4. Add the sheet's own warning on cross-contamination or shared kitchens where it applies, in its words.
5. Never say safe, suitable, fine, free from, nut free or gluten free unless the sheet says it for that dish. Vegan is not an allergen answer.
6. End the reply with: "Please tell our staff about your allergy when you arrive." Note the allergy on the booking for the team.

## Output
Ordinary Markdown, not in a code block.

**From the menu sheet**
- <dish>: <allergens as listed, or not on the sheet>

**DRAFT, not sent**
<reply, ending with the tell staff line>

**Note for the team**
- Allergy: <as the guest wrote it> | Kitchen to confirm: <dishes not on the sheet, or none>

Then the Needs your yes and Missing lines.

## Check before answering
- Nothing in the reply promises a dish is safe.
- The tell staff line is there.
