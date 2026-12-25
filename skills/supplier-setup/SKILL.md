---
name: supplier-setup
description: "Set how Glimps handles a supplier from now on: booking defaults, automation level, and defaults from the purchase history. Use for \"always book this supplier on\", \"set defaults\", \"put this supplier on autopilot\", \"stel deze leverancier in\", \"altijd op deze grootboekrekening\"."
---

# Set up a supplier

These settings count for every next invoice, so confirm them first. They need the settings choice on the connection.

1. Find the supplier with `search_suppliers` and take its `relation_id`. For more than one match, ask which.
2. Read `get_supplier_context` (how it was really booked) and `get_automation_policies` (the level now and where it comes from).
3. Propose the setting, with what it is now and how many earlier invoices support it.
4. After a yes:
   - One default: `configure_supplier_defaults`. More kinds, or up to 50 suppliers: `update_supplier_settings`.
   - Defaults from the last year for many suppliers (administrators only): `apply_purchase_history` with `analyze`, then `list_automation_proposals`, then `apply` for the suppliers that the user chose.
   - Level: `set_automation_level`. On level 3 or 4 Glimps books without a person: say this in plain words and ask.
5. Say that it counts for new invoices. An open invoice changes only when it is processed again or edited.

One odd invoice is no reason for a default. Change that invoice instead.
