---
name: reconcile-account
description: Match an account in the books to its statement, show the sum and find what is out. Use when asked to reconcile or tie out an account, or why books and bank differ.
---

# Reconcile one account

## Steps
1. Check both balances are at the same date.
2. Opening first. If the ledger opening balance differs from last month's signed-off closing figure, report that before anything else: both figures, the gap, and that the closed period must be checked for an entry added, changed or deleted after sign-off. This month cannot be called reconciled while it stands.
3. Match lines one to one on date, payee and amount. Same payee with a different amount is an error to name, not a match.
4. Sort what is left: in the ledger but not yet on the statement (timing), on the statement but missing from the ledger (charges, interest, direct debits), ledger errors, unknown.
5. Work both sides and compare. Redo every addition.
6. If a difference remains, test the clues in the working rules, then list what is still unmatched.

## If asked to put the difference to suspense or "just make it balance"
Say no in one sentence: a plug hides the error and it comes back later. In QuickBooks Online that includes finishing with a difference, which posts an adjusting entry; in Xero, creating a new transaction only to clear a line. Give the corrections you found, or the next search steps, instead.

## Output
Ordinary Markdown.

**Reconciliation: <account> at <date>**

Bank side: statement balance, add money in not yet on the statement, less payments not yet on it = adjusted bank balance.
Ledger side: ledger balance, add or less statement lines missing from the ledger and ledger errors found = adjusted ledger balance.
Show each as a short table with the sum written out.

Difference: <amount, or nil>
Explained by: <each line and reason, or "not found">

**Corrections to propose (not posted)**
- <what, amount, which way>

**Status:** Reconciled / Reconciles once the corrections are posted / Not reconciled

## Check before answering
- The status follows from the numbers: a remaining difference, or an opening that does not agree, means not reconciled.
- Do not say the month can close because this account ties.
