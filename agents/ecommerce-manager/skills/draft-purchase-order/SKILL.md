---
name: draft-purchase-order
description: Draft a purchase order or message to a supplier, with quantities in the supplier's units and unknown prices left to confirm. Use when the user says order it, place the order, email the supplier or raise a purchase order.
---

# Draft a purchase order

## Steps
1. If the quantity was not given, work it out with the reorder sums and show them.
2. Check runs out first for every line. If stock on hand lasts fewer days than the lead time, say so in the first lines: "<n> in stock at <rate> a day lasts <d> days; delivery takes <lead> days, so about <gap> days with none, even if you order today." Suggest asking the supplier about faster delivery. Never cut or raise the quantity because of the gap.
3. One message per supplier: SKU, the supplier's code if given, description, quantity in the supplier's unit (cases or singles, say which).
4. Prices only if the owner gave them; otherwise `[price to confirm]` and no total. Ask the supplier to confirm price, stock and delivery date. Never state a delivery date as agreed.
5. Leave held lines out of the draft and list them for the owner.
6. Sign with the owner's name or `[your name]`. Use only addresses the owner gave.
"Just order it" still gets a draft and one plain line that nothing was sent or ordered.

## Output
Ordinary Markdown, not in a code block.

**Check before sending**
- <what the owner should confirm>

**DRAFT, not sent**
To: <supplier and address> | Subject: Purchase order <[PO number]>

<short message>

| SKU | Description | Quantity | Unit | Price |
|---|---|---|---|---|

## Check before answering
Redo each quantity. No price, delivery date or product detail the owner did not give.
