# Awesome-Financial-Reporting-Dashboards

## Top Financial Reporting & Dashboards Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Executive Financial Dashboards & Scorecards, FP&A Management & Board Packs, Multi-Entity Financial Reporting, BI-as-Code & Semantic Metric Layers, Self-Service Financial BI & Open-Source Accounting Cockpits*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Reporting & Dashboards**. These reporting suites, interactive BI platforms, semantic metric engines, and accounting cockpits connect to General Ledgers, ERPs, payment gateways, and banking feeds—transforming raw financial data into real-time P&L, Balance Sheet, Cash Flow, burn-rate, runway, variance, and SaaS unit-economics dashboards.



**Examples** include Intuit Financial Dashboard (QuickBooks Online & Enterprise Performance Center), Fathom, Jirav, Mosaic (HiBob FP&A), Datarails, Cube Cloud, Vena Solutions, Planful, Spotlight Reporting, and Syft Analytics (Xero) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship self-service BI & executive dashboard platforms (Apache Superset, Metabase, Frappe Insights, Lightdash, Redash, Evidence), real-time KPI & React/Python dashboard libraries (Grafana, Tremor, Vizro), accounting & cash-flow cockpit suites (ERPNext, Odoo Community, Akaunting, Bigcapital, Actual Budget, Firefly III, Maybe Finance), and semantic/spreadsheet/ELT tools (Cube, dbt Core, Grist, xlwings, Airbyte) — ideal for CFOs, FP&A leads, financial controllers, chartered accountants, and BI engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Intuit Financial Dashboard (QuickBooks Performance Center & Spreadsheet Sync)](https://intuit.com)** | Built-in cloud financial dashboard and reporting suite inside QuickBooks Online and Enterprise featuring customizable P&L, Balance Sheet, Cash Flow, KPI scorecards, and live Excel-linked management packs. | $38/mo (QuickBooks Online Simple Start, 1 user) | 30-day free trial (full feature access; cannot stack with promo discounts) | ~$21.45B annual revenue (FY26); ~$70B–$130B+ market cap (NASDAQ: INTU) |
| **[Vena Solutions](https://venasolutions.com)** | Complete financial reporting and FP&A platform combining a native Microsoft Excel interface with a centralized OLAP database, workflow approvals, and audit-ready management dashboards. | ~$75,000/yr+ first-year mid-market deployment (~$450/user/mo avg) | No free tier; no free trial (sales-led demo only) | >$100M ARR (est. $116M–$148M revenue; ~$450M+ raised) |
| **[Planful](https://planful.com)** | Cloud Financial Performance Management (FPM) suite automating structured budgeting, financial consolidation, cash-flow forecasting, and executive management reporting. | ~$40,000–$50,000+/yr median mid-market contract | No free tier; no free trial (sales-led demo only) | Est. $100M–$250M annual revenue (PE-backed by Vector Capital) |
| **[Datarails](https://datarails.com)** | Excel-native FP&A and financial reporting solution automating ERP/CRM data consolidation, variance analysis, and interactive web dashboards while preserving native Excel models. | ~$6,000–$24,000/yr (Professional tier, ~2 users, 1 integration) | No free tier; no free trial (sales-led demo & PoC only) | ~$550M valuation (Series C); est. $50M–$92M ARR |
| **[Jirav](https://jirav.com)** | All-in-one FP&A and financial dashboard software uniting driver-based financial modeling, workforce planning, three-statement reporting, and executive KPI scorecards. | ~$10,000/yr (Direct Starter); $50/mo (Accounting Firm Controller Essentials) | No free tier; no free trial (demo-first evaluation only) | ~$128M valuation (Series B); est. $4M–$10M+ ARR |
| **[Syft Analytics (by Xero)](https://syftanalytics.com)** | Interactive financial reporting, multi-currency consolidation, and benchmarking platform transforming Xero, QuickBooks, and Sage ledger data into visual management reports. | $23–$25/mo (standalone base plan; included in select Xero plans) | 14-day free trial (full dashboard & consolidation access) | Up to $70M acquisition by Xero (2024; $40M upfront) |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A reporting hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and dimensional rollups bi-directionally. | $40/developer/mo + ~$0.10/CCU ($99/mo minimum spend) | Forever Free ($0/mo): max 2 single-instance deployments, 1 API instance, 2 Cube Store workers, 1,000 queries/day | ~$46.7M total VC funding (Series B; valuation undisclosed) |
| **[Mosaic (Strategic Finance / HiBob FP&A)](https://mosaic.tech)** | Strategic finance platform connecting ERP, CRM, HRIS, and billing data in real time to automate SaaS financial metrics, headcount reporting, and board-ready cash-flow dashboards. | ~$24,000+/yr historical median ACV (now custom HiBob bundle) | No free tier; no free trial (sales-led demo only) | ~$35M acquisition by HiBob (2025) |
| **[Spotlight Reporting](https://spotlightreporting.com)** | Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting firms using Xero, QuickBooks, Sage, and custom executive board packs. | $75/mo (single-org CFO plan); $329/mo (Standard Practice, up to 10 orgs) | 14-day free trial (no credit card required; sample Xero/QBO/Sage integrations) | Est. $10M–$11M annual revenue (~$3.6M+ VC raised) |
| **[Fathom](https://fathomhq.com)** | Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel spreadsheets. | $59/mo (Fathom Pro Starter, 1 company); $67/mo (Portfolio, up to 100 companies) | 14-day free trial (full feature access, no credit card required) | Undisclosed (subsidiary of The Access Group) |



## Open-Source GitHub Projects



- **[Apache Superset (`apache/superset`)](https://github.com)**  

  Flagship enterprise-grade open-source Business Intelligence and data visualization platform offering 40+ chart types, SQL Lab, RBAC/row-level security, scheduled reports, and high-concurrency executive dashboards.



- **[Metabase (`metabase/metabase`)](https://github.com)**  

  User-friendly open-source BI and financial dashboard platform enabling founders and finance teams to build interactive cash-flow, P&L, and cohort scorecards with scheduled Slack/email digests.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL over DuckDB, PostgreSQL, or Snowflake.



- **[Frappe Insights (`frappe/insights`)](https://github.com)**  

  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down P&L, cash runway, aging receivable/payable, and margin dashboards.



- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  

  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic financial metrics (ARR, Gross Margin, Burn Rate, Working Capital) as self-service dashboards.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs.



- **[Grafana (`grafana/grafana`)](https://github.com)**  

  Ubiquitous open-source real-time dashboard and TV wallboard engine visualizing live Stripe/payment volume, bank balances, burn rate, and threshold alerts over PostgreSQL/ClickHouse.



- **[ERPNext (`frappe/erpnext` - Financial Statements & Accounting Dashboards)](https://github.com)**  

  Comprehensive 100% open-source enterprise ERP featuring built-in Accounting overview workspaces, Profit & Loss, Balance Sheet, Cash Flow, Accounts Receivable/Payable aging, and budget-vs-actual charts.



- **[Odoo Community Edition (`odoo/odoo` - Accounting & Spreadsheet Dashboards)](https://github.com)**  

  Modular open-source business suite uniting double-entry accounting, bank/cash journal cards, aged receivables, and interactive spreadsheet KPI dashboards linked directly to live ledgers.



- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  Modern, self-hosted open-source double-entry accounting suites built with Laravel/Vue and TypeScript/React providing clean cash-flow health dashboards, P&L snapshots, and overdue invoice trackers.



- **[Redash (`getredash/redash`)](https://github.com)**  

  Battle-tested open-source SQL query and dashboarding tool connecting to 50+ databases and APIs with parameterized financial KPIs, threshold alerts, and wallboard sharing.



- **[Tremor (`tremorlabs/tremor`)](https://github.com)**  

  Popular open-source React component library engineered specifically for building sleek, Tailwind-styled financial KPI cards, area/bar charts, sparklines, and executive reporting portals.



- **[Vizro (`mckinsey/vizro`)](https://github.com)**  

  Open-source low-code Python toolkit developed by McKinsey for rapidly assembling modular, executive-grade Plotly/Dash financial reporting applications with minimal boilerplate.



- **[Grist (`gristlabs/grist-core`) & xlwings (`xlwings/xlwings`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrid and Python-Excel bridge empowering FP&A teams to build scenario models, live ERP-connected Excel workbooks, and dynamic dashboards.



- **[Actual Budget (`actualbudget/actual`) & Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Local-first and self-hosted open-source financial health and cash-flow engines providing net-worth tracking, category burn charts, account reconciliation, and multi-currency reporting.



- **[Maybe Finance (`maybe-finance/maybe`)](https://github.com)**  

  Modern, sleek open-source wealth and financial overview OS built with Ruby on Rails offering unified multi-account balance tracking, cash-flow analytics, and asset/liability visualizations.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion platforms automatically syncing Xero, QuickBooks, NetSuite, Stripe, Razorpay, Shopify, and PostgreSQL accounting records into dashboard databases.



- **[dbt Core (`dbt-labs/dbt-core`) & DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Industry-standard open-source SQL transformation and in-process analytical database engines computing accurate cash runway, net burn, debtor days (DSO), and cohort retention metrics.



- **[Gotenberg (`gotenberg/gotenberg`) & Carbone (`carboneio/carbone`)](https://github.com)**  

  High-reliability open-source PDF and Office report generators converting live HTML/Markdown/JSON financial dashboards into pixel-perfect, board-ready archival management packs.
