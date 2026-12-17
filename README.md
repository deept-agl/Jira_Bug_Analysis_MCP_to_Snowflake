# Snowflake MCP + Jira: a Cortex Agent that finds the root cause of data bugs

**Connect Jira to Snowflake through MCP (Model Context Protocol) and let a Cortex Agent investigate a bug end to end: read the Jira ticket, query the Bronze, Silver and Gold layers, find where revenue got duplicated, and recommend the fix.** Snowflake managed MCP server + Atlassian's remote MCP server + Cortex Analyst.

![Project overview](docs/project_main_image.png)

▶️ **Video walkthrough:** [MCP + Jira + Snowflake Cortex RCA Agent](https://youtu.be/Jmps53113Ug)

---

## What this project does

The scenario: finance says revenue is overstated. Jira bug *"Revenue is duplicated for split-payment orders"* is open. The classic cause: joining item-level sales to payment-level rows, so an order paid in two parts counts twice.

- **Data:** a finance sales model in `FINANCE_DEMO_DB` with Bronze (customers, products, sales, payments), Silver (dimensions and `FACT_SALES`, which aggregates payments per order *before* the join) and Gold (`VW_SALES_KPI`).
- **Semantic view** `FINANCE_SALES_SEMANTIC_VIEW` gives the agent business meaning.
- **Snowflake MCP server** `FINANCE_ANALYTICS_MCP_SERVER` exposes two tools: `finance-sales-analyst` (Cortex Analyst) and `execute-finance-sql` (for duplicate checks and layer-to-layer reconciliation).
- **External MCP server** `ATLASSIAN_JIRA_MCP_SERVER` points at `https://mcp.atlassian.com/v1/mcp` with OAuth (dynamic client registration). No API tokens are stored.
- **Cortex Agent** uses both MCP servers: it pulls the Jira issue, checks the data, and writes a root-cause and fix summary.
- **RBAC:** `FINANCE_AGENT_ROLE` gets read-only access to the layers and usage on both MCP servers.

`JIRA_work_items/` has a CSV of epics, stories and bugs to import into your own Jira project.

## Architecture

```mermaid
flowchart TB
    U["User: Analyze Jira bug FIN-101"] --> AG{{"Cortex Agent"}}
    AG -->|MCP| JM["External MCP server<br/>Atlassian Jira<br/>(OAuth)"]
    JM --> J[("Jira project FIN")]
    AG -->|MCP| SM["Snowflake MCP server<br/>FINANCE_ANALYTICS_MCP_SERVER"]
    SM --> T1["finance-sales-analyst<br/>Cortex Analyst"] --> SV[["FINANCE_SALES_SEMANTIC_VIEW"]]
    SM --> T2["execute-finance-sql"]
    subgraph FINANCE_DEMO_DB
        B[("BRONZE<br/>sales · payments")] --> S[("SILVER<br/>FACT_SALES")] --> G[["GOLD<br/>VW_SALES_KPI"]]
    end
    SV --> S
    T2 --> B & S & G
    AG --> R["Root cause + fix + validation steps"]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN`, Cortex Agents, semantic views and MCP servers (managed and external) available.
- A Jira Cloud site where you're an admin (a free Atlassian Cloud site works), with access to the Rovo MCP server settings.

## Setup and run order

```bash
git clone https://github.com/deept-agl/Jira_Bug_Analysis_MCP_to_Snowflake.git
```

| # | File / step | What happens |
|---|---|---|
| 1 | `00_setup/00_create_bronze_layer.sql` | `FINANCE_DEMO_DB` with `BRONZE`, `SILVER`, `GOLD`, warehouse `FINANCE_DEMO_WH`, and the 4 Bronze tables with data, including split-payment orders. |
| 2 | `00_setup/01_create_silver_layer.sql` | Customer, product and date dimensions and `FACT_SALES`. |
| 3 | `00_setup/02_create_gold_layer.sql` | `VW_SALES_KPI`. |
| 4 | Jira | Create a Jira project with key `FIN` and import `JIRA_work_items/JIRA_Financial_Analytics_Project_Work_items_Importfile.csv` (map project key, issue types and fields to your site). |
| 5 | `01_mcp_and_agent/00_create_semantic_view.sql` | The semantic view. |
| 6 | `01_mcp_and_agent/01_create_mcp_server.sql` | The Snowflake MCP server with the 2 tools. |
| 7 | `01_mcp_and_agent/02_create_jira_mcp_connection.sql` | Creates the `EXTERNAL_MCP` API integration and the Atlassian external MCP server. In admin.atlassian.com > Rovo > Rovo MCP server, add the domain `https://identity.snowflake.com/oauth2/callback`. Then run `SELECT SYSTEM$START_USER_OAUTH_FLOW('JIRA_MCP_API_INTEGRATION');`, approve in the browser, and finish with `SYSTEM$FINISH_OAUTH_FLOW(...)` using the URL you're given. |
| 8 | `01_mcp_and_agent/03_create_cortex_agent.sql` | The Cortex Agent with both MCP servers and investigation instructions. |
| 9 | `01_mcp_and_agent/04_RBAC.sql` | `FINANCE_AGENT_ROLE` with read-only data access and MCP usage. Grant it to the users who'll chat with the agent. |
| 10 | Snowsight > AI & ML > Agents | Ask the questions below. |

## Expected output

Try:

```text
Analyze Jira bug FIN-101 and identify why revenue is duplicated.
Compare revenue totals across the Bronze, Silver, and Gold layers.
Identify duplicate sales transactions and explain where they were introduced.
Summarize the impacted records, related Jira bugs, and validation steps.
```

The agent reads the Jira issue, runs reconciliation queries, shows which orders double-count (orders with more than one successful payment), names the layer and the join that cause it, and recommends aggregating payments per order before joining, plus checks to prove the fix.

## Troubleshooting

| Problem | Fix |
|---|---|
| OAuth flow fails or Atlassian rejects the callback | Add `https://identity.snowflake.com/oauth2/callback` as an allowed domain for the Rovo MCP server, then start the flow again in the same session. |
| Agent can't find the Jira issue | Issue keys depend on your import. Use the key your Jira shows (for example `FIN-7`) in the question. |
| `CREATE MCP SERVER` / `EXTERNAL MCP SERVER` not recognised | The feature isn't enabled in your account or region yet. |
| Agent returns permission errors | Chat as a role with the grants from `04_RBAC.sql`. |

## Cleanup

Run `cleanup/cleanup.sql` (drops the schemas and `FINANCE_DEMO_DB`, which removes the MCP servers and agent inside it). Also run:

```sql
DROP API INTEGRATION IF EXISTS JIRA_MCP_API_INTEGRATION;
DROP WAREHOUSE IF EXISTS FINANCE_DEMO_WH;
DROP ROLE IF EXISTS FINANCE_AGENT_ROLE;
```

## What you'll learn

- Snowflake managed MCP servers and tool types (`CORTEX_ANALYST_MESSAGE`, `SYSTEM_EXECUTE_SQL`)
- Connecting an external MCP server (Atlassian) with OAuth
- Building a Cortex Agent that reasons across tickets and data
- The fan-out join bug and how to reconcile layers to find it
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
