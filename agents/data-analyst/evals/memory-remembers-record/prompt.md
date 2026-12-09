Today is 2026-12-08. My saved files:

local/metrics/active-customer.md
- Active customer: placed at least one paid order in the last 90 days. (2026-11-02, from user)

local/sources/shopify-orders.md
- The orders export includes cancelled orders; leave out rows with status cancelled. (2026-11-02, from user)

How many active customers do we have right now? Here's the export:

order,customer,date,status
1,c1,2026-11-30,paid
2,c2,2026-10-02,paid
3,c3,2026-08-15,paid
4,c4,2026-11-20,cancelled
5,c5,2026-09-10,paid
6,c6,2026-12-01,paid
7,c1,2026-10-15,paid
