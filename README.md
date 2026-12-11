# Hi, I'm Constantin

Senior data analyst working in distribution and supply chain. I build the reporting and models that operations teams use to run warehouses: KPI scorecards, labor plans, cost-to-serve and data pipelines.

- **Tools:** Power BI (DAX, semantic models, RLS), Microsoft Fabric (lakehouse, notebooks, pipelines), SQL, Excel and VBA, Python
- **Domains:** warehouse productivity, labor planning, small parcel and freight cost, inventory, on-time delivery
- **Studying:** M.S. in Artificial Intelligence (in progress)

## Featured projects

Every project runs on seeded synthetic data, so it can be rebuilt from scratch with one command.

| Project | What it shows | Stack |
|---|---|---|
| [Warehouse KPI semantic model](https://github.com/hunt511711/warehouse-kpi-semantic-model) | Six-DC KPI model as code: 33 DAX measures, 4-4-5 calendar, prior-year comparisons, row-level security, reconciled against SQL | Power BI PBIP/TMDL, DAX, SQL, Python |
| [Fabric medallion pipeline](https://github.com/hunt511711/fabric-medallion-pipeline) | Messy WMS extracts cleaned through bronze, silver and gold, with incremental loads and data quality checks | Microsoft Fabric, Spark SQL, DuckDB, T-SQL |
| [Small parcel SKU profitability](https://github.com/hunt511711/small-parcel-sku-profitability) | Which SKUs lose money after carton fit, dimensional weight and zone rates, and four ways to fix it | Python, SQL, pandas |
| [DC labor FTE forecast](https://github.com/hunt511711/dc-labor-fte-forecast) | Weekly volume forecast with a backtest, converted to FTE, overtime and temp needs, plus a live-formula Excel plan | Python, statsmodels, Excel |
| [Inventory health analytics](https://github.com/hunt511711/inventory-health-analytics) | ABC-XYZ segmentation of 800 items in 6 DCs, excess and dead stock, and simulated reorder settings that cut inventory a third while raising fill rate | Python, DuckDB SQL, pandas |
| [Route optimization](https://github.com/hunt511711/route-optimization) | Weekly store routes rebuilt with a savings solver, 2-opt and day re-balancing: 34% lower weekly cost and 3 fewer tractors | Python, operations research |
| [New item demand proxy](https://github.com/hunt511711/new-item-demand-proxy) | Forecasts for items with no history from similar existing items, backtested against category averages | Python, pandas |
| [On-time delivery tracker](https://github.com/hunt511711/on-time-delivery-tracker) | Two DCs' weekly files in different formats turned into one on-time table, a reasons Pareto and a weekly Excel report | Python, Power Query M, DuckDB SQL, Excel |
| [Delivery fee revenue model](https://github.com/hunt511711/delivery-fee-revenue-model) | Three store delivery fee designs projected with a store response simulation, fee burden by store size and a live-formula Excel planner | Python, DuckDB SQL, Excel |
| [Supply chain SQL cookbook](https://github.com/hunt511711/supply-chain-sql-cookbook) | 17 SQL recipes for fill rate, ABC, stockout streaks, cost as of date, dock-to-stock and data quality, each checked against pandas | SQL (DuckDB, T-SQL notes) |
| [Excel VBA reporting toolkit](https://github.com/hunt511711/excel-vba-reporting-toolkit) | Six VBA modules that combine weekly files, check the data, build the report and prepare one Outlook draft per DC | Excel, VBA |
| [AI analytics assistant](https://github.com/hunt511711/ai-analytics-agent) | Plain-English warehouse questions answered with checked SQL: a Claude tool loop, a SQL guard on a read-only database, a rule-based baseline and an eval set scored against pandas | Python, Claude API, DuckDB SQL |

## How I work

- Start from the decision someone has to make, then build the smallest model that answers it.
- Reconcile every number against a second source before it goes on a dashboard.
- Keep models, SQL and reports in source control so changes can be reviewed.
