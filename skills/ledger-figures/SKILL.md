---
name: ledger-figures
description: "Answer questions about the bookkeeping figures of the administration: result, balance sheet, cost changes, who owes money, and ledger entries. Use for \"how is our result\", \"why are costs higher\", \"who still has to pay us\", \"wat is het resultaat\", \"waarom zijn de kosten hoger\", \"openstaande debiteuren\"."
---

# Ledger figures

These tools read the general ledger. They exist only for an administrator who allowed the figures, in an administration that has them. If they are absent, say so. Do not replace them with invoice spend: that only covers invoices in Glimps.

1. Unsure about administration, group or year: `get_ledger_status`.
2. Choose:
   - Result: `get_profit_and_loss`. Balance: `get_balance_sheet`.
   - By account, month or cost center: `analyze_result`.
   - Why something changed: `explain_result_change`. Give its Exact links.
   - Money owed, both ways: `list_ledger_open_items`. Largest customers or suppliers: `get_relation_totals`.
   - Single entries: `search_ledger_entries`.
3. With every figure, name the administration, the periods and when it was updated (`basis.updated_at`).
4. Say every limitation, above all when payroll is left out: the result then looks better than it is.

Quote the totals of the tools. Never estimate a missing figure. Lead with the answer, then the two or three causes that explain most of it.
