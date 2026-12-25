---
name: open-work
description: "Go through the open purchase invoices in Glimps: what is open, what blocks each invoice and what to do first. Use for \"what is open\", \"what blocks my invoices\", \"wat staat er open\", \"waarom staat deze factuur nog open\", or a daily start of the invoice work."
---

# Open work

1. Call `list_open_items`. When the question can be about more than one administration, call `list_administrations` first, and use `open_items_across_administrations` for a total over all of them.
2. Glimps shows the list on a screen in clients that support it. Then do not repeat the rows: say what stands out. Without a screen, give a short table with supplier, number, amount and reason.
3. Group by reason, blockers before warnings. Name the oldest or largest invoices, and say what a person must do.
4. When an item has `recommended_next_tool` and that tool is available, offer the step. Change nothing before the user agrees.
5. A changed supplier bank account is never handled here. A person checks it in Glimps.

Check `completeness` and `pagination.next_cursor` before you give a total. Always name the administration.
