---
name: month-review
description: Give a one-screen summary of how the business did in a month or quarter. Use when someone asks how did we do last month, how is the business doing, for a P&L summary, or for the numbers before a CEO, board or investor update.
---

1. Profit and loss for the period and the one before. For QuickBooks, call
   `read_quickbooks_report` for each period on the same basis. If they come back as cash,
   read both on accrual too. For other systems, call
   `compare_finance_periods` once with `statement: income_statement`. If you don't know
   the accounting system, `list_connected_integrations` shows it.
2. `read_finance_range` once for the account that moved most, with months that span both
   periods and `group_by: ["vendor"]`, or `["class", "department"]` for revenue. For
   QuickBooks this ledger is accrual, so on a cash report call what it shows a possible
   driver, from the first sentence on, and leave out bills that are fully unpaid.
   If the ledger has no data for a QuickBooks company, list its `Bill` records for both
   periods with `read_quickbooks` instead and compare the totals by vendor. Item lines name no
   account and are usually cost of goods. Leave out lines on other accounts and bills in
   another currency. Name the vendors that moved most, any bill that looks entered twice, and
   how much of the change bills explain. Card, cheque and journal spending is not in them.
3. `list_playbook_inbox` and `list_playbook_runs` without a `playbook_id`, to see
   whether the numbers can still change. A later success clears an earlier failure only when
   both cover the same company and month, so check that before calling it a retry.

Write one screen, under 150 words besides the table:

- **First two sentences:** profit, how it changed, and the main reason. When cash and
  accrual disagree, such as a cash profit that is an accrual loss, give both here.
- **Table:** revenue, expenses, profit and margin, with the earlier period and change.
- **What moved:** up to three bullets, each with an amount and its vendor or account.
- **Still open:** approvals waiting, runs that failed and an open period, since these
  can change the result.
- **Last line:** company, currency, cash or accrual when the report names it, and last sync
  date. Then one useful follow-up question.

Read several companies on one basis, and say a combined total still includes what they
charge each other. Profit is not cash in the bank, so say this summary does not cover
cash or runway when asked.
