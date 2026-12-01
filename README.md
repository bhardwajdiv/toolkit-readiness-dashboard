# Toolkit Readiness Dashboard (Power BI)

A 3-page Power BI report built on my own research into **100 SaaS apps**: how each one authenticates, who can get API access, whether it has an MCP server, and whether an integration can be built today.

The research behind it was done by an AI agent and then checked by hand on a random sample of 20 apps. This report shows both the results and how accurate the agent was.

- Research repo: [composio-app-research](https://github.com/bhardwajdiv/composio-app-research)
- Live research page: [bhardwajdiv.github.io/composio-app-research](https://bhardwajdiv.github.io/composio-app-research/)
- PDF export: [Toolkit_Readiness_Dashboard.pdf](Toolkit_Readiness_Dashboard.pdf)

## Pages

### 1. Overview: which apps can be built now?
![Overview](screenshots/1_overview.png)

KPI strip (total, build-now, with friction, needs outreach, not buildable, official MCP, self-serve %) and a verdict-by-category breakdown with category and verdict slicers.

### 2. Auth & Access: what does it take to connect?
![Auth and access](screenshots/2_auth_and_access.png)

Auth methods across all apps, an access-model heatmap by category, and an "easy wins" list: the 47 apps that are build-now **and** have an official MCP server.

### 3. Data Quality: how far can the AI research be trusted?
![Data quality](screenshots/3_data_quality.png)

Accuracy per field before and after the agent's self-verification loop, plus every answer that the human check found wrong.

## Key findings

- **61 of 100** apps can be built now; **31** need a paid plan, trial or app review first; only **3** are not buildable.
- **75%** have an official MCP server, and **68%** offer self-serve API access (free or trial).
- OAuth2 is the most common auth method (62 apps), followed by bearer/personal tokens (49) and API keys (44).
- The human check found the agent **75% accurate on its first pass** but **70% after its own verify loop**: the loop fixed 4 answers and broke 9. Auth methods fell from 70% to 55%, mostly from name collisions with similarly named companies and over-long auth lists.

## How it is built

**Data** (`data/`)
| File | Rows | What it holds |
|---|---|---|
| `apps.csv` | 100 | One row per app: category, auth methods, access model, API type, MCP status, verdict, blocker |
| `accuracy_by_field.csv` | 10 | Accuracy per field, first pass vs after the verify loop |
| `human_check_misses.csv` | 30 | Each wrong answer: what the agent said vs what the docs say |

**Power Query**
- `app_auth` is a reference query on `apps`: `auth_methods` ("OAuth2; API key") is split by delimiter **into rows**, trimmed and cleaned, giving one row per app per auth method.
- Headers promoted and types set on all three sources.

**Model**
- `apps[id]` 1 → * `app_auth[id]`
- `apps[app]` 1 → * `human_check_misses[app]`
- `accuracy_by_field` stands alone.

**DAX measures**
```DAX
Total Apps     = COUNTROWS(apps)
Build Now      = CALCULATE([Total Apps], apps[verdict] = "build-now")
With Friction  = CALCULATE([Total Apps], apps[verdict] = "build-with-friction")
Needs Outreach = CALCULATE([Total Apps], apps[verdict] = "needs-outreach")
Not Buildable  = CALCULATE([Total Apps], apps[verdict] = "not-buildable")
Official MCP   = CALCULATE([Total Apps], apps[mcp] = "official")
Self-serve %   = DIVIDE(
                   CALCULATE([Total Apps], apps[access] IN {"self-serve-free", "self-serve-trial"}),
                   [Total Apps])
```

## Open it yourself

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
2. Open `Toolkit_Readiness_Dashboard.pbix`.
3. To refresh from the CSVs, point the three sources at this repo's `data/` folder: **Transform data → Data source settings → Change Source**.

## Tools

Power BI Desktop · Power Query (M) · DAX · CSV data from a Python research agent.

## License

MIT. The data is public information gathered from each app's own documentation.
