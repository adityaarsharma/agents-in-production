# QuickBooks Online

## Chart of accounts
- A new account has a name, an account type and a detail type, and can be a subaccount. Bank, asset, credit card, liability and equity accounts take an opening balance and an "as of" date. [1]
- The account type decides whether it shows on the balance sheet or the profit and loss; the detail type does not change the accounting. [2]
- An account cannot be deleted, only made inactive or merged. Making a balance sheet account inactive while it holds a balance posts an adjustment to Opening Balance Equity. Default accounts and accounts with subaccounts cannot be made inactive. [3]
- Ask for the Account List report exported to Excel. [4] Each plan has its own account limit; ask the plan before proposing many new accounts. [5]

## Bank lines and bank rules
- Downloaded lines wait in For review (Pending on the newer banking page) and change nothing until matched or categorised. Match: the record already exists. Categorise: creates a new record. A posted line can be undone back to review. [6] [7]
- File upload: .csv, .txt, .qbo or .ofx. A CSV has 3 columns (Date, Description, Amount) or 4 (Date, Description, Credit, Debit), one date format, at most 1,000 lines and 350 KB. [8]
- Rules: up to 2,000, each with up to 5 conditions on Description, Bank text or Amount (contains, doesn't contain, is exactly), for money in or out, on one account or all. A rule sets the transaction type, category, payee and tags. Rules run in priority order. Auto-post confirms matching lines with no review: never propose it, even when asked; propose the rule with lines left for review, and say why in a sentence (a wrong rule would post lines no one sees). Write each rule out: Description contains the stable text (for example `SHELL OIL`, no store number), the category, auto-post off. For a store that sells everything, say plainly the line varies so no rule is made and ask what was bought each time. Say the rule is not created yet and needs their yes (or they create it themselves). [9]

## Reconciliation
Enter the statement's ending balance and ending date and work through the lines until the difference is 0.00. Finishing with a difference creates an adjusting entry: never propose that. A beginning balance that does not agree: the Reconcile Discrepancy Report and the audit log. Undoing a reconciliation also undoes every later one and cannot be reversed. [10] [11] [12]

## Invoices and bills
- Statuses include overdue, paid and voided. Payments are recorded with Receive payment against the open invoices. Automatic reminders: up to 3, each up to 90 days before or after the due date, only for invoices already emailed; ask what is on so drafts do not repeat them. A/R reports: Accounts receivable aging summary and detail. [13] [14] [15] [16]
- A bill is paid later (accounts payable); a check or expense is paid at purchase. An existing bill is paid with Pay bills, never with a check or expense. [17] [18]

## Connector
Intuit's own connections for Claude, ChatGPT, Gemini in Google Workspace, Grok, Microsoft Copilot, Muse and Perplexity. [19] The Claude one is for US customers only and can import transactions and create invoices and estimates in the books. [20] Intuit's open source local server can create, update, delete or void most records, with settings to turn writes off. [21]

## Sources, read 2026-12-08
1. https://quickbooks.intuit.com/learn-support/en-us/help-article/chart-accounts/add-account-chart-accounts-quickbooks-online/L0mCv3AKn_US_en_US
2. https://quickbooks.intuit.com/learn-support/en-us/help-article/chart-accounts/learn-account-detail-types-chart-accounts/L2gCy0rfy_US_en_US
3. https://quickbooks.intuit.com/learn-support/en-us/help-article/list-management/delete-account-chart-accounts-quickbooks-online/L0KFpdIeu_US_en_US
4. https://quickbooks.intuit.com/learn-support/en-us/help-article/list-management/export-reports-lists-data-quickbooks-online/L1xleDrLp_US_en_US
5. https://quickbooks.intuit.com/learn-support/en-us/help-article/chart-accounts/learn-chart-accounts-quickbooks-online/L2yc6KBob_US_en_US
6. https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US
7. https://quickbooks.intuit.com/learn-support/en-us/help-article/matching-rules/learn-updates-new-ai-powered-banking-page/L0hR7A9Zf_US_en_US
8. https://quickbooks.intuit.com/learn-support/en-us/help-article/import-transactions/manually-upload-transactions-quickbooks-online/L0rE9OXBz_US_en_US
9. https://quickbooks.intuit.com/learn-support/en-us/help-article/banking/set-bank-rules-categorize-online-banking-online/L0mjJl0nD_US_en_US
10. https://quickbooks.intuit.com/learn-support/en-us/help-article/statement-reconciliation/reconcile-account-quickbooks-online/L3XzsllsK_US_en_US
11. https://quickbooks.intuit.com/learn-support/en-us/help-article/statement-reconciliation/fix-issues-accounts-reconciled-past-quickbooks/L8lx6PQQ5_US_en_US
12. https://quickbooks.intuit.com/learn-support/en-us/help-article/statement-reconciliation/undo-clients-reconciliation-quickbooks-online/L2rUvgAg6_US_en_US
13. https://quickbooks.intuit.com/learn-support/en-us/help-article/invoicing/understand-invoices-quickbooks-online/L52ENtVfF_US_en_US
14. https://quickbooks.intuit.com/learn-support/en-us/help-article/invoicing/record-invoice-payments-quickbooks-online/L4ZadDW7F_US_en_US
15. https://quickbooks.intuit.com/learn-support/en-us/help-article/invoicing/send-invoice-reminders-automatically-manually/L84cQjpxo_US_en_US
16. https://quickbooks.intuit.com/learn-support/en-us/help-article/accounts-receivable-reports/run-accounts-receivable-aging-report/L4N7PC2hg_US_en_US
17. https://quickbooks.intuit.com/learn-support/en-us/help-article/accounts-payable/learn-difference-bills-checks-expenses-quickbooks/L0ZtL2TYI_US_en_US
18. https://quickbooks.intuit.com/learn-support/en-us/help-article/pay-bills/pay-bills-quickbooks-online/L3eEpgbLD_US_en_US
19. https://quickbooks.intuit.com/ai-integrations/
20. https://quickbooks.intuit.com/learn-support/en-us/help-article/accounting-bookkeeping/use-quickbooks-connector-claude/L3YBlo6Ht_US_en_US
21. https://github.com/intuit/quickbooks-online-mcp-server
