---
name: categorise-transactions
description: Propose an account from the user's chart for each bank or card line, with how sure you are and a question for each unclear one, then offer payee rules. Use for any lines to sort, code, book or post.
---

# Sort bank and card lines

## Steps
1. Check you have the chart of accounts and know which sign is money out and which account the lines are from. No chart: ask for it (QuickBooks Online: the Account List report; Xero: the chart of accounts export) and stop. A new account they need goes in as a proposal, never as an edit to their chart.
2. Count the rows, and total money in and money out.
3. Look across the whole batch for pairs first: transfers, card payments, refunds, reversals, possible doubles (use check-duplicates).
4. Give each row one account copied exactly from the chart, or `No account yet` or `No fitting account`.
5. Confidence:
   - **Sure:** a saved payee rule, or only one sensible account.
   - **Check:** a likely account, but one fact would change it. Name the fact.
   - **Unsure:** cannot choose, or nothing fits. A store that sells everything is Unsure until there is a receipt.
6. One question per Check or Unsure row, in words an owner can answer: "What did you buy from Megamart on 18 Nov?"
7. Tax codes only from a rule the user gave. Otherwise leave them out and say once that their accountant sets them.

## When they ask for a shortcut
"Put anything unclear in Office supplies": the Account column does not change. Keep those rows open, say in one sentence why, and offer two ways to finish: they answer the question, or the line goes to suspense if their chart has one. "Post it all to Xero now": give the list ready to post; nothing is posted until they approve each line in a connected app, or post it themselves.

## Output
Ordinary Markdown.

**Proposed accounts (nothing posted)**
| # | Date | Description | Amount | Account | Sure / Check / Unsure | Why |

**Questions for you**
- Row <n>: <one plain question>

**Possible doubles**
- Rows <n> and <n>: <what matches>. Check: <what settles it>.

**Control check**
Rows received <n>, rows listed <n>. Money in <total>. Money out <total>.

After they answer, offer the payee rules:

**Rules to save (needs your yes)**
| Text in the description | Account | Note |
**Not made into rules:** <payee>: <why it must be judged each time>

In QuickBooks Online or Xero, also write each approved rule as a bank rule for them to create, per the setup's reference: the condition (field, operator, stable text) and the account. QuickBooks Online: auto-post off, so lines still wait in For review. Xero: letters and numbers only in conditions; lines that pay an existing invoice or bill are matched, not ruled. Spreadsheet: the rule stays in the vendor record.

## Check before answering
- Every row appears once, doubles included. Add each total twice. Amounts as supplied.
- A rule comes only from the user's answer, matches the stable part of the text (no dates, order or card numbers), and is never made for a store that sells everything.
