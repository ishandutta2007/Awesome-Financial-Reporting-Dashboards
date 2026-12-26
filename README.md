![Awesome Financial Reporting & Dashboards](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discrrd-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Reporting-Dashboards/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Financial-Reporting-Dashboards?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Reporting-Dashboards/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Financial Reporting & Dashboards

> **Curated List of SaaS/Commercial FP&A Platforms & Open-Source Financial BI Projects**  
> *Executive Financial Dashboards • FP&A Management & Board Packs • Multi-Entity Consolidation • BI-as-Code & Semantic Metric Layers • Open-Source Accounting Cockpits*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Financial Reporting, FP&A, and Executive Dashboards**. These reporting suites, interactive BI platforms, semantic metric engines, and accounting cockpits connect to General Ledgers, ERPs, payment gateways, and banking feeds—transforming raw financial data into real-time P&L, Balance Sheet, Cash Flow, burn-rate, runway, variance, and SaaS unit-economics dashboards.

**Examples** include Intuit Financial Dashboard (QuickBooks Online & Enterprise Performance Center), Vena Solutions, Planful, Datarails, Jirav, Syft Analytics (Xero), Cube Cloud, Mosaic (HiBob FP&A), Spotlight Reporting, and Fathom.

**Open-source emphasis**: Heavily expanded with active self-hosted projects for flagship self-service BI & executive dashboards (Grafana, Apache Superset, Metabase, Streamlit, Redash, Plotly Dash, Evidence, Lightdash, Frappe Insights), accounting & cash-flow cockpits (Odoo, Maybe Finance, ERPNext, Actual Budget, Firefly III, Akaunting, Bigcapital), and semantic/spreadsheet/ELT tools (DuckDB, Airbyte, Cube, dbt Core, Gotenberg, Grist, Vizro, Tremor, xlwings, Carbone, dlt) — ideal for CFOs, FP&A leads, financial controllers, chartered accountants, and BI engineers.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **FP&A software market** is estimated at **$4.6B–$4.9B in 2025** and projected to reach **$5.6B–$6.7B in 2026** (~8%–10.5% CAGR), while the broader **financial reporting & close software market** exceeds **$16.6B** annually. Market structure is **moderately concentrated at the enterprise apex** (dominated by Anaplan, Workday Adaptive, Oracle Cloud EPM, and OneStream) and **highly fragmented across the mid-market and SMB tiers**, where Excel-native hybrids, web-first FP&A suites, and BI overlays compete fiercely.

---

## 💼 SaaS / Hosted Platforms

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

---

## 🔓 Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source real-time dashboard and TV wallboard engine visualizing live Stripe/payment volume, bank balances, burn rate, and threshold alerts over PostgreSQL/ClickHouse.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-grade open-source Business Intelligence and data visualization platform offering 40+ chart types, SQL Lab, RBAC/row-level security, scheduled reports, and high-concurrency executive dashboards.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite uniting double-entry accounting, bank/cash journal cards, aged receivables, and interactive spreadsheet KPI dashboards linked directly to live ledgers.

- **[Maybe Finance (`maybe-finance/maybe`)](https://github.com/maybe-finance/maybe)** [![GitHub_Stars](https://img.shields.io/github/stars/maybe-finance/maybe?style=social&color=white)](https://github.com/maybe-finance/maybe/stargazers)  
  Modern, sleek open-source wealth and financial overview OS built with Ruby on Rails offering unified multi-account balance tracking, cash-flow analytics, and asset/liability visualizations.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and financial dashboard platform enabling founders and finance teams to build interactive cash-flow, P&L, and cohort scorecards with scheduled Slack/email digests.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Fastest way for finance and data teams to turn Python scripts into interactive financial modeling, scenario-planning, and executive KPI web apps.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database engine ideal for fast local/embedded financial aggregations, cash runway calculations, and Parquet/CSV ledger analytics.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Comprehensive 100% open-source enterprise ERP featuring built-in Accounting overview workspaces, Profit & Loss, Balance Sheet, Cash Flow, Accounts Receivable/Payable aging, and budget-vs-actual charts.

- **[Actual Budget (`actualbudget/actual`)](https://github.com/actualbudget/actual)** [![GitHub_Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  Local-first, privacy-focused open-source budgeting and cash-flow engine offering envelope budgeting, account reconciliation, and custom financial reporting.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Battle-tested open-source SQL query and dashboarding tool connecting to 50+ databases and APIs with parameterized financial KPIs, threshold alerts, and wallboard sharing.

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  Self-hosted open-source personal and small-business financial manager with double-entry bookkeeping, net-worth tracking, category burn charts, and multi-currency reporting.

- **[Plotly Dash (`plotly/dash`)](https://github.com/plotly/dash)** [![GitHub_Stars](https://img.shields.io/github/stars/plotly/dash?style=social&color=white)](https://github.com/plotly/dash/stargazers)  
  Open-source Python framework for building reactive, analytical financial reporting portals, portfolio risk dashboards, and executive scorecards.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data ingestion platform automatically syncing Xero, QuickBooks, NetSuite, Stripe, Shopify, and PostgreSQL accounting records into dashboard databases.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source SQL transformation framework computing version-controlled cash runway, net burn, DSO, and SaaS cohort retention metrics.

- **[Gotenberg (`gotenberg/gotenberg`)](https://github.com/gotenberg/gotenberg)** [![GitHub_Stars](https://img.shields.io/github/stars/gotenberg/gotenberg?style=social&color=white)](https://github.com/gotenberg/gotenberg/stargazers)  
  Docker-powered stateless API converting live HTML/Markdown financial dashboards into pixel-perfect, board-ready archival PDF management packs.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet-database hybrid empowering FP&A teams to build scenario models, granular access-controlled budgets, and dynamic dashboards.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Self-hosted open-source online accounting software built with Laravel/Vue providing clean cash-flow health dashboards, P&L snapshots, and overdue invoice trackers.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic financial metrics (ARR, Gross Margin, Burn Rate, Working Capital) as self-service dashboards.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Open-source Python library for building lightweight, schema-evolving financial data pipelines from billing, banking, and ERP APIs into DuckDB or Postgres.

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com/bigcapitalhq/bigcapital)** [![GitHub_Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers)  
  Modern open-source double-entry accounting and financial reporting suite built with TypeScript and React for real-time P&L, Balance Sheet, and cash-flow visibility.

- **[Vizro (`mckinsey/vizro`)](https://github.com/mckinsey/vizro)** [![GitHub_Stars](https://img.shields.io/github/stars/mckinsey/vizro?style=social&color=white)](https://github.com/mckinsey/vizro/stargazers)  
  Open-source low-code Python toolkit developed by McKinsey for rapidly assembling modular, executive-grade Plotly/Dash financial reporting applications with minimal boilerplate.

- **[Tremor (`tremorlabs/tremor`)](https://github.com/tremorlabs/tremor)** [![GitHub_Stars](https://img.shields.io/github/stars/tremorlabs/tremor?style=social&color=white)](https://github.com/tremorlabs/tremor/stargazers)  
  Popular open-source React component library engineered specifically for building sleek, Tailwind-styled financial KPI cards, area/bar charts, sparklines, and executive reporting portals.

- **[xlwings (`xlwings/xlwings`)](https://github.com/xlwings/xlwings)** [![GitHub_Stars](https://img.shields.io/github/stars/xlwings/xlwings?style=social&color=white)](https://github.com/xlwings/xlwings/stargazers)  
  Open-source Python-Excel bridge empowering FP&A teams to automate live ERP-connected Excel workbooks, scenario models, and dynamic reporting packs.

- **[Carbone (`carboneio/carbone`)](https://github.com/carboneio/carbone)** [![GitHub_Stars](https://img.shields.io/github/stars/carboneio/carbone?style=social&color=white)](https://github.com/carboneio/carbone/stargazers)  
  High-reliability open-source template-based PDF/Office report generator turning JSON financial payloads into pixel-perfect invoices and board packs.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down P&L, cash runway, aging receivable/payable, and margin dashboards.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source projects. Please keep descriptions factual, link to official sites/repositories, and follow the existing table/list formatting.

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-Reporting-Dashboards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-Reporting-Dashboards&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Financial Reporting & Dashboards**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing your favorite financial BI or FP&A tools
- 📢 **Sharing** it with your finance, FP&A, or data engineering team
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This list is for informational and educational purposes only. Pricing, free-tier/trial limits, company valuations, and Stars_Counts are subject to change over time—always verify directly with the vendor or official repository.
