![Glimps: your purchase invoices, in the chat](.github/images/banner.png)

# Glimps for Claude

Work on your Exact Online purchase invoices from the chat. Ask what is open, find out why an invoice is stuck, and see what you spent. If your administrator allows it, you can also fix, book and approve invoices.

[Website](https://useglimps.com/en/agentic/mcp) · [Documentation](https://docs.useglimps.com/ai/mcp) · [Privacy](https://useglimps.com/en/privacy) · [Support](mailto:support@useglimps.com)

## What you can ask

| For | Ask |
|---|---|
| **Open work** | "What is blocking my invoices this week?" |
| **Fix an invoice** | "Which purchase order belongs to this invoice?" |
| **Book** | "Which invoices are ready to book?" |
| **Approve** | "Which invoices wait for my approval?" |
| **Spend** | "How much did we spend per supplier this year?" |
| **Suppliers** | "Always book this supplier on office costs." |
| **Bookkeeping figures** | "Why are our costs higher than last year?" |

You can ask in English or Dutch. What you see depends on your role in Glimps. Bookkeeping figures need the Glimps Excel feed and an administrator who allows them.

## What it looks like

Glimps shows the answer on a screen in the chat, in assistants that support it.

**Which invoices are ready to book?**

![A list of invoices that are ready to book, three of them selected, with a button to book them](.github/images/ready-to-book.png)

**How much did we spend per supplier this year?**

![Total spend with a bar for each supplier](.github/images/spend.png)

<details>
<summary>More screens</summary>

**What is blocking my invoices this week?**

![A list of open invoices with the reason why each one is stopped](.github/images/open-work.png)

**Which invoices wait for my approval?**

![A list of invoices that wait for approval](.github/images/approvals.png)

</details>

<sub>The companies and amounts in these pictures are invented.</sub>

## Connect

You need a Glimps account.

1. Install the plugin in Claude.
2. Connect Glimps when Claude asks for it, and sign in with your Glimps account.
3. Choose what the assistant may read and do.

To use Glimps without the skills of this plugin, open **Settings > Connectors** in Claude, click **Add custom connector** and paste this link:

```
https://useglimps.com/mcp
```

For ChatGPT and other assistants, follow [the documentation](https://docs.useglimps.com/ai/mcp).

## You stay in control

- **Read only by default.** Changing, booking and approving work only when an administrator switches this on and you allow it when you connect.
- **Never more than your own role.** The assistant can do nothing in Glimps that you cannot do yourself.
- **It cannot pay.** Glimps has no way to pay an invoice.
- **Bookings are final in the chat.** When booking is allowed, it runs at once and cannot be undone from the chat.
- **You can disconnect at any time**, in Glimps or in your assistant.

## What is in this plugin

The plugin holds the connection to Glimps and eight skills that teach Claude how to do the work well.

| Skill | What it does |
|---|---|
| [`glimps-basics`](skills/glimps-basics/SKILL.md) | Picks the right administration, reads results, knows the limits |
| [`open-work`](skills/open-work/SKILL.md) | Shows what is open and what to do first |
| [`fix-invoice`](skills/fix-invoice/SKILL.md) | Finds and solves why one invoice is stopped |
| [`book-invoices`](skills/book-invoices/SKILL.md) | Checks what is ready, books it and reports each result |
| [`approve-invoices`](skills/approve-invoices/SKILL.md) | Goes through the invoices that wait for you |
| [`supplier-setup`](skills/supplier-setup/SKILL.md) | Sets how a supplier is handled from now on |
| [`spend`](skills/spend/SKILL.md) | Answers questions about purchase spend |
| [`ledger-figures`](skills/ledger-figures/SKILL.md) | Answers questions about results, balance and open items |

## Help

Questions or a problem? Mail [support@useglimps.com](mailto:support@useglimps.com). See also the [terms](https://useglimps.com/en/terms) and the [license](LICENSE).
