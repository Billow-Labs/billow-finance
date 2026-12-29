---
name: explain-variance
description: Explain why a figure moved between two periods, down to the vendor, bill or journal entry behind it. Use when someone asks why spend, revenue, margin or profit went up or down, what drove a change, or wants a flux analysis. For a comparison with budget use budget-commentary.
---

1. `list_connected_integrations` once, unless you already know the accounting system.
2. The change itself:
   - **QuickBooks:** `read_quickbooks_report` for each period, both on the same basis.
     These are the figures to quote. If they come back as cash, read both periods on
     accrual too.
   - **NetSuite and others:** `compare_finance_periods` once for both periods, with the
     `statement` that fits. If it returns `ambiguous_context`, ask which ledger they mean.
3. `read_finance_range` once for the accounts that moved most, up to three, with their
   `account_external_ids` and months that span both periods. Use `group_by: ["vendor"]` for
   costs and `["class", "department"]` for revenue, because Billow cannot split revenue by
   customer. QuickBooks reports show no account IDs, so take them from
   `get_finance_graph_context` with `section: "accounts"`.
   If Billow has no ledger data for a QuickBooks company, use its `Bill` records, or `Invoice`
   for revenue. List both periods with `read_quickbooks`, follow `next_page`, total them by
   vendor or customer and compare the two periods. Item lines name no account and are usually
   cost of goods. Leave out lines on other accounts and bills in another currency. Say how
   much of the change bills explain, since card, cheque and journal spending is not in them.
   Skip step 4.
4. `explain_finance_number` for the largest change found in step 3, to find
   the bill or journal entry. Use the `known_at` and `snapshot_digest` of that period.

Write the answer in this order:

- **First sentence:** the size of the change and its main driver, both in money.
- **Table by account:** up to four accounts with before, after and change. Add an
  "Everything else" row so the changes add up to the total.
- **Evidence:** the vendor, document number and memo behind the main driver. When an entry
  looks wrong, such as a bill entered twice, show what the change would be without it.
- **Last line:** company, currency, cash or accrual when the report names it, last sync
  date, and whether the period is open.

For QuickBooks, steps 3 and 4 read the ledger, which is always accrual. A bill there shows
what was charged, not when it was paid. On a cash report, look up the bill's balance with
`read_quickbooks`: a fully unpaid bill cannot explain a cash change. Call any other a possible
driver, from the first sentence on, since its payment date is not shown. If accrual moved by
a different amount, add one sentence with that change and the account behind the difference.

A bill or memo supports a reason. A vendor's total shows only where the money went, so
when no document explains it, say the reason is not known. For revenue, name a customer
only when an entry does.
If a read is incomplete or a month was not ingested, say so before giving a total.
