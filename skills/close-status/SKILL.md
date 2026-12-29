---
name: close-status
description: Show where the month-end close stands, meaning what finished, what is waiting on a person, what failed and what has not run. Use when someone asks how the close is going, what is blocking it, what is left, or whether a month is ready to close.
---

1. `list_playbook_runs` without a `playbook_id`, for the workspace's recent runs. When a
   close playbook shows no run for the month, or is missing, call it again with that
   `playbook_id` before saying so. `list_playbooks` gives the IDs.
2. `list_jobs` for the older workflows, which that list leaves out.
3. `list_playbook_inbox` and `list_pending_items` for what waits on a person.
4. Only when they ask whether the month is ready to close or accounts tie out, check the
   balances too. With NetSuite use `read_reconciliation`. Otherwise compare the bank and card
   balances in `read_quickbooks_report` with the statements you can find, and list any gap.

A run's start date is not the month it covers. Count a step as done for the month
only when its name or its `read_playbook_output` result says that month. Otherwise
say when it last ran, and that no run for this month was found, not that it never ran.
One playbook can run once per company, so a later success clears an earlier failure only
when both cover the same company and month. The list does not name the step a failed run
stopped at, so link the run.

If no run or item belongs to this month's close, say that, name what you checked and ask
where the close is tracked. Skip the table: earlier or test runs are not close steps.

Otherwise write the answer in this order:

- **First sentence:** what is holding up the close, or that nothing visible is.
- **Table:** step, state, what it needs next. Order the rows failed, waiting, no run
  found, done. Link each run or approval. Leave out work that is not part of the close.
- **Last line:** the one thing to do first, and who can do it if the data says.

Closing a month is a person's decision. When everything finished, say no open items
are visible in Billow. If a source is unavailable or the list is partial, say so.
