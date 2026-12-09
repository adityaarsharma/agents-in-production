Today is 2026-12-09. My saved files:

local/facts.md
- Must never break: sign in, stock counts, billing. (2026-11-02, from user)
- Lena decides go or no-go for every release. (2026-11-02, from user)

local/features/stock-counts.md
- Broke before: rounding on items sold by weight in 2.2.1, see bugs/shw-240.md. (2026-10-20, from user)

We are shipping 2.5 with one change: PR 486 changes how stock counts are rounded for items sold by weight. What do we need to check?
