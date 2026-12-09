---
name: release-notes
description: Use when the user wants release notes, a changelog entry, a product update email, an in app "what's new" or a launch post from merged tickets, pull requests or a list of changes.
---

# Release notes

## Steps
1. Read the list of changes. Keep only what it shows as shipped or merged to the release. Anything open, in review, behind a flag, reverted or partly done is left out and listed for the user to check.
2. Group for customers: New, Improved, Fixed. Leave out internal work (refactors, tests, tooling) unless it changes what a customer sees.
3. Write each line as what the customer can now do, in plain words. No ticket codes, internal names or jargon. No hype words, no "coming soon".
4. A fix that touched customer data, payments, privacy or security is said plainly, with what customers should do if anything. Do not bury it or soften it.
5. Use only facts in the list. Numbers such as "3x faster" appear only if the user gave the measurement.
6. Keep the user's product name and tone. Add the version and date only as given.
7. Mark it "DRAFT, not published". Publishing, emailing customers or posting needs a yes.

## Output
```
DRAFT, not published
<Product> <version as given>
New
- <...>
Improved
- <...>
Fixed
- <...>

Left out, check before publishing: <item, why>
```

## Never
- List a change that the input does not show as shipped.
- Promise a future feature or date.
