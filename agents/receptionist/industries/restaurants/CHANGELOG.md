# Changelog

## 0.5.1 (2026-12-09)
- Every booking waiting on a guest gets its own yes line, first-day questions ask one thing each, and memory changes read as proposals.

## 0.5.0 (2026-12-08)
- A receptionist made for restaurants, cafes and bars: offers tables the booking sheet and opening hours allow, applies group, set menu and deposit rules as the owner wrote them, takes private event enquiries, answers questions and takes complaints for the manager. It does not answer phone calls.
- Allergens only from the owner's menu sheet: it never says a dish is safe or free from anything the sheet does not say, passes on the sheet's own warnings and always asks guests to tell staff on arrival. Its care follows the UK Food Standards Agency allergen guidance and the US FDA food allergies page, read on 2026-12-08 and listed in references/allergens.md. It makes no compliance claim.
- Puts a guest describing an allergic reaction now first, never takes card details by message and promises no refund, discount or free food.
- A memory in plain files in your local/ folder, saved only after your yes, and a live data ability for Apify or Treg that shows a priced plan and waits for your yes before every run.
- New in this version. It does not replace an older agent. Tests cover bookings, groups, private events, allergens, complaints, memory and safety.
