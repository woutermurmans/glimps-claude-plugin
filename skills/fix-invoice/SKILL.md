---
name: fix-invoice
description: "Solve why one invoice in Glimps is stopped: missing coding, wrong amounts, unknown supplier, a purchase order difference, a possible duplicate or a missing approver. Use for \"why is this invoice stuck\", \"fix the coding\", \"change the ledger account\", \"waarom loopt deze factuur vast\", \"codeer deze factuur\", \"which order belongs to this invoice\", \"zoek de order bij deze factuur\", \"koppel de inkooporder\"."
---

# Fix one invoice

1. Read it: `invoice_details` for lines, coding and readiness, and `list_open_items` with `invoice_id` for the reason. For the stops that the user can confirm: `get_invoice_history`, section `stops`.
2. Solve the reason:

| Reason | Do |
|---|---|
| Coding missing or wrong | `get_supplier_context` for how this supplier was booked before, `list_accounting_options` for valid codes, then `update_invoice_coding` |
| Amounts or lines wrong | `get_invoice_document_evidence` to read the document, then `update_invoice` or `manage_invoice_line` |
| Supplier not found | `search_suppliers`, then `update_invoice`. A new one only when the user wants it: `save_supplier` writes to the accounting system |
| Purchase order not known, or no order number on the invoice | `find_purchase_order_for_invoice`. Show the invoice lines next to the order lines, with the differences. When several orders fit, or none does, say so and let the user choose. After the user agrees: `update_invoice` with `purchase_order_numbers`, then `match_purchase_order` |
| Purchase order known, but it differs | `get_purchase_order_match`, then `match_purchase_order`. A difference above the tolerance needs the exact amount that the user accepts |
| Possible duplicate, or not an invoice | Show why. `confirm_invoice_check` only after the answer of the user |
| No approver | `list_approval_options`, then ask who. `process_invoice` takes the approver while sending: it books the invoice or first asks the approver, so only when the user wants that too |
| Amount for the G-account missing or too high | Ask the user for the amount, then `set_invoice_options` with `g_account_amount` (0: do not split the payment) |
| Something a colleague knows | `manage_question` with the words of the user |
| Bank account changed | A person checks this in Glimps |

3. Propose the change with old and new value and why. Make it when the user agrees or already asked for exactly this.
4. Read the invoice again and say what is still open. Booking is a separate decision.

Use codes that the tools return, never a guess. Do not start `reprocess_invoice` after a manual fix: it decides the coding again, and with autopilot on it can book.
