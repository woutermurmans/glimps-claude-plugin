---
name: spend
description: "Answer questions about purchase spend from the invoices in Glimps: per supplier, month or ledger account, over time or across administrations. Use for \"what did we spend on\", \"compare suppliers\", \"hoeveel gaven we uit aan\", \"kosten per maand\"."
---

# Spend

1. Choose the tool:
   - Spend of a supplier, month or ledger account: `invoice_spend_summary`.
   - Several administrations: `spend_across_administrations`.
   - Something named inside invoices, such as a car, a person or a contract: `search_invoice_content`, then `get_invoice_document_evidence` with up to 10 `invoice_ids` in one call, and add up from those excerpts.
   - Official figures from the ledger, such as the result or the balance sheet: the ledger tools, when they are available. Invoice spend is not the same as booked costs.
2. State the period and the administration, and whether amounts include VAT: totals per supplier or month do, totals per ledger account do not. Never add different currencies.
3. Glimps shows the groups on a screen in clients that support it. Then give the conclusion, not the rows again.
4. Say it when `completeness` is not complete, or when nothing was found and why.
