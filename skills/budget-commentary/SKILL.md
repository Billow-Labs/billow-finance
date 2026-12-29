---
name: budget-commentary
description: Compare a month with its budget and write short commentary for a CFO or board. Use when someone asks for budget vs actual, BvA, variance commentary, whether the team is over or under budget, or what was not planned.
---

1. Find the budget. With NetSuite connected, call `list_connected_integrations` for
   the connection, `read_netsuite` for the subsidiary, then `read_budget_vs_actual`,
   following `next_offset` to the last page.
   Without NetSuite, or when it fails or returns `budget_unavailable` or `incomplete`, use
   `search_finance_reports` to find a budget report. If there is none, ask for the plan.
   QuickBooks actuals come from `read_quickbooks_report`, on the basis the budget uses.
2. Keep the rows that matter: a variance of at least 10% of budget, or spend against a
   zero budget. Use the person's own threshold when they give one.
3. Find the reason for those rows only. Call `read_finance_range` once for the month and the
   one before with the budget's `connection_id`, their `account_external_ids` and
   `group_by: ["vendor"]`. Keep the rows whose `entity_external_id` is the budget's
   subsidiary. Then use `explain_finance_number` for the vendor that rose most.

Write the answer in this order:

- **First sentence:** the largest overrun and the largest shortfall in money, even when
  one is under the threshold. Say so when the reason for either is not confirmed.
- **Table of the rows that matter:** account, actual, budget, variance, comment.
- **Comment:** at most 14 words that give the reason, such as "Likely Northwind annual
  capacity true-up, $38,000". The budget holds account totals only, so a charge is a likely
  reason, and "not in plan" needs a document that says so. When nothing explains a row, write
  "Unplanned <account> costs" if its budget was zero, else "Reason not confirmed", and leave
  it for the budget owner.
- **No budget loaded:** name those accounts on one line. An empty budget is unknown, not
  zero, so give no overall total while any are missing.
- **Last line:** budget name, subsidiary, currency and when it was read.

Compare with budget, not with last month, unless asked for both.
