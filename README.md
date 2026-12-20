# Billow for Finance

Ask Claude what changed in your synced books and which entries explain the change. You can also review pending questions, approvals and playbook runs. Both connections are read-only.

## New to Billow?

[Create a Billow account](https://app.thebillow.ai/signup) or [book a 30-minute call with Billow](https://cal.com/team/billow/discovery-call). A call is optional. To see workspace data, you need approved access and the relevant books synced or playbooks enabled.

## Connect your workspace

Sign in to the correct Billow workspace for each connection you want. You can use either one independently.

- **Synced financials only** connects `billow-books` to [Billow Synced Financials](https://backend.thebillow.ai/mcp/finance/). Claude can read permitted accounts, activity, income and expenses, period comparisons and available journal details. Movements alone cannot establish an ending balance.
- **Playbooks only** connects `billow` to [Billow Playbooks](https://backend.thebillow.ai/mcp/playbooks/). Claude can see pending items, saved playbooks and run status. Open a returned Billow link to answer, approve or start work.

If Claude asks you to add the connections manually, open [Billow Synced Financials](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Billow+Synced+Financials&connectorUrl=https%3A%2F%2Fbackend.thebillow.ai%2Fmcp%2Ffinance%2F) or [Billow Playbooks](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Billow+Playbooks&connectorUrl=https%3A%2F%2Fbackend.thebillow.ai%2Fmcp%2Fplaybooks%2F). Check the server address before signing in. Choose **Synced financials only** for `/mcp/finance/` and **Playbooks only** for `/mcp/playbooks/`. If the address ends in `/mcp/` alone, cancel and add the matching connection first.

On Claude Team or Enterprise, an owner can add [Synced Financials](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Billow+Synced+Financials&connectorUrl=https%3A%2F%2Fbackend.thebillow.ai%2Fmcp%2Ffinance%2F) or [Playbooks](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Billow+Playbooks&connectorUrl=https%3A%2F%2Fbackend.thebillow.ai%2Fmcp%2Fplaybooks%2F) in organization settings. Each member signs in and approves their own access.

Existing playbook access stays separate. Neither connection requires write access. Disconnect either one in Billow Settings under MCP access.

## Try it

- “Compare operating expenses last quarter with the previous quarter. Which accounts changed most?”
- “Show the journal entries behind the change in legal expenses and tell me when the books last synced.”
- “What needs my attention in Billow? Group approvals and questions separately.”
- “Find my month-end close playbook and walk me through its steps.”

## Data and support

Claude receives the data returned by the connected tools. This can include sensitive financial figures, account names, journal details, vendor names, question text and playbook steps. Only request information you can share with Claude. Ask your workspace admin about missing access.

[Support](https://thebillow.ai/support) · [Privacy policy](https://thebillow.ai/privacy-policy) · [Terms of use](https://thebillow.ai/terms)
