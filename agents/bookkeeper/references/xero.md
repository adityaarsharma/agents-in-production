# Xero

## Chart of accounts
- Each account has a unique code of up to 10 characters, a name of up to 150, a type under assets, liabilities, equity, expenses or revenue, and a default tax rate. [1]
- Ask for the export: Chart of accounts, then Export (a CSV without year to date balances or bank account numbers). [2]
- Import: Code, Name, Type and Tax Code are required, at most 1,000 rows with the header. The file replaces the chart: accounts left out of it are archived, balances in it overwrite conversion balances, and changing a code and a name together archives the old account and makes a new one. Excel drops leading zeros from codes. So give new accounts as a list to add by hand, or the full chart with every existing row unchanged; never a file of only the new rows. Give each new account a real code: unused, 10 characters or fewer, near its type's existing codes (not a `[code]` placeholder), with leading zeros kept. End by saying nothing has been imported or changed. [3]

## Bank lines and bank rules
- CSV statement import: Date and Amount are required, money in and out in one Amount column with money out negative. Remove opening and closing balance columns. A payee must match the contact name exactly, or a duplicate contact is made. At most 100,000 rows. [4]
- Bank rules are for lines with no invoice or bill; a line that pays an existing invoice or bill is matched with find and match. [5]
- Rule types: spend money, receive money, transfer money. Conditions on payee, description, reference or amount (equals, contains, starts with), all or any to match. Conditions and titles hold only letters and numbers. A rule only suggests: the line is reconciled when the user clicks OK. Rules apply in their order on the Bank rules screen, the most restrictive at the top. [5] [6]

## Reconciliation
First enter all transactions, check the opening balance, and check the statement balance in Xero matches the real bank. Each statement line is matched to an existing transaction (invoice, bill, payment, spend or receive money) and confirmed with OK, or a new one is created. Lines from before the bank feed started are imported by hand. [7]

## Invoices and bills
- Invoice reminders are on by default for new organisations, with three scheduled and up to five. They go to the contact's primary person, and a customer or one invoice can be left out. Ask what is on so drafts do not repeat them. [8]
- Recording a bill payment does not pay anything from the bank. A full payment moves the bill from Awaiting payment to Paid; a part payment leaves it in Awaiting payment; an overpayment makes a credit note. [9]

## Connector
Xero's Remote MCP at https://api.xero.com/mcp/v1: paid developer plans for real organisations, free plans reach only the demo organisation. Each call acts on one organisation and its tools do not ask before changing data, so name the organisation in every change you propose. [10]

## Sources, read 2026-12-08
1. https://central.xero.com/0/article/Components-of-an-account-in-your-chart-of-accounts
2. https://central.xero.com/0/article/Export-or-print-your-chart-of-accounts
3. https://central.xero.com/0/article/Import-a-chart-of-accounts
4. https://central.xero.com/0/article/Import-a-CSV-bank-statement
5. https://central.xero.com/0/article/About-bank-rules
6. https://central.xero.com/0/article/Create-a-bank-rule
7. https://central.xero.com/0/article/Reconcile-your-bank-account
8. https://central.xero.com/0/article/How-invoice-reminders-work
9. https://central.xero.com/0/article/Record-payment-of-a-bill
10. https://developer.xero.com/faq/remote-mcp
