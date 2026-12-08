# Awesome Budgeting & Forecasting [![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

<div align="center">
  <img src="assets/banner.svg" alt="Awesome Budgeting & Forecasting — curated FP&A platforms, budgeting software and open-source forecasting libraries" width="100%"/>
</div>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Budgeting-Forecasting?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Budgeting-Forecasting/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Budgeting-Forecasting?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Budgeting-Forecasting/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

---

# 🚀 Awesome Budgeting & Forecasting

> 🌟 A curated directory of **FP&A software**, **budgeting software**, **forecasting tools**, **cash-flow forecasting platforms**, **driver-based planning** suites, Excel-native financial modeling tools, **open-source budgeting apps**, self-hosted ERP budget engines, and time-series forecasting libraries — covering **Rolling Forecasts**, **Budget vs. Actuals variance analysis**, and **Cash Flow Modeling**.

**Keywords:** FP&A software · budgeting software · forecasting software · financial planning and analysis · rolling forecast · driver-based planning · scenario modeling · cash flow forecasting · budget vs actuals · variance analysis · open-source budgeting app · self-hosted ERP budgeting · time-series forecasting library · Excel FP&A.

**Last updated:** December 2026 · **Maintained by** [@ishandutta2007](https://github.com/ishandutta2007)

---

## 📌 Overview

As CFOs, finance teams, and business operators move from static annual spreadsheets to continuous rolling forecasts, scenario modeling, and real-time budget-vs-actuals variance analysis, **Budgeting & Forecasting Software (FP&A)** connects ERP/accounting actuals with operational headcount, revenue, and cash-flow drivers.

This repository tracks the end-to-end budgeting, forecasting, and financial planning stack:

- ☁️ **SaaS / Hosted Platforms**: Enterprise & next-gen FP&A platforms (**Workday Adaptive Planning**, **Pigment**, **Planful**), Excel-native FP&A suites (**Vena**, **Datarails**, **Cube**), driver-based SMB planning (**Jirav**), and cash-flow & financial intelligence tools (**Xero Budget Manager**, **Fathom**, **Float**).
- 🛠️ **Open-Source GitHub Projects**: Local-first & self-hosted personal/team budgeting platforms (**Actual Budget**, **Firefly III**, **Maybe Finance**, **GnuCash**, **Budgets**), ERP budgeting & cost-center suites (**ERPNext**, **Odoo**, **Akaunting**, **Dolibarr**), open-source OLAP/planning engines (**Apache Superset**, **Metabase**), and programmatic time-series & financial forecasting libraries (**Prophet**, **NeuralForecast**, **StatsForecast**, **Darts**, **Chronos**, **CausalImpact**).
- 📑 **Financial Modeling & Planning Standards**: Multi-dimensional OLAP cubes (`MDX / XMLA`), three-statement financial modeling (`P&L`, `Balance Sheet`, `Cash Flow Statement`), and statistical forecasting pipelines (`ETS`, `ARIMA`, `Prophet`, `Foundation Time-Series Models`).

---

## 📑 Table of Contents

- [💡 What is Budgeting & Forecasting Software?](#-what-is-budgeting--forecasting-software)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [❓ FAQ: Budgeting & Forecasting Software](#-faq-budgeting--forecasting-software)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)

---

## 💡 What is Budgeting & Forecasting Software?

| Category / Layer | Modeling Architecture | Primary Focus |
|:---|:---|:---|
| **Enterprise & Multi-Dimensional FP&A** | Cloud OLAP Modeling Engine + ERP Sync | 🏢 Driver-based headcount, revenue, and OpEx planning, multi-entity consolidation, what-if scenario modeling, and rolling forecasts (`Adaptive Planning`, `Pigment`, `Planful`). |
| **Excel-Native FP&A & SMB Cash Flow** | Two-Way Excel Sync or Direct Ledger API | 📊 Keeping native Excel spreadsheets as the front-end UI backed by a centralized database (`Vena`, `Datarails`, `Cube`) or automating 13-week cash-flow forecasts (`Float`, `Fathom`). |
| **Open-Source Budgeting & Time-Series ML** | Self-Hosted Ledgers + Statistical/AI Forecasting | 🛠️ Zero-based envelope budgeting (`Actual Budget`), ERP budget controls (`ERPNext`), and Python time-series forecasting (`Prophet`, `StatsForecast`, `Darts`). |

---

## 📊 Sector Overview & Market Dynamics

> **Estimated market size:** The global Financial Planning & Analysis (FP&A) and corporate budgeting software market exceeds **$6.5 billion in annual spend** and is compounding at roughly **10–12% CAGR**, with planning, consolidation, and AI-assisted variance commentary driving most of the growth. Adjacent demand comes from ERP-embedded budgeting (a multi-billion slice of the ERP market) and cloud FP&A for SMBs, which is the fastest-growing sub-segment.

> **Fragmentation vs. concentration:** The sector is **moderately fragmented, tipping toward consolidation at the top**. No vendor holds a double-digit share of FP&A software as a whole: Workday Adaptive Planning, Oracle EPM, SAP Analytics Cloud, OneStream, and Anaplan form a concentrated enterprise tier, but the long tail of Excel-native, driver-based, and cash-flow specific tools (Vena, Datarails, Cube, Jirav, Fathom, Float) plus a thriving open-source movement (Actual Budget, Firefly III, ERPNext, Maybe) keeps the mid-market and SMB layers highly competitive. It is **not a winner-take-all market** — buyers choose on modeling flexibility, ERP fit, and price rather than on a single de-facto standard.

Enterprise organizations rely on **Workday Adaptive Planning**, **Pigment**, and **Planful**; mid-market finance teams favor Excel-connected platforms (**Datarails**, **Vena**, **Cube**) or driver-based **Jirav**; and SMBs use **Xero Budget Manager**, **Fathom**, and **Float** — while open-source communities actively build on **Actual Budget**, **Firefly III**, **ERPNext**, and **Prophet**.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS platforms for corporate FP&A, budgeting, scenario planning, and cash-flow forecasting. Companies are **sorted by size (market cap / valuation / revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Modeling & ERP Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Workday Adaptive Planning](https://workday.com)** | **~$65B+ parent market cap** (NASDAQ: WDAY; $8B+ Workday annual revenue) | 🔵 Enterprise cloud FP&A leader powered by **Elastic Hypercube Technology** for driver-based budgeting, workforce planning, scenario modeling, and consolidation. | Multi-dimensional web & Excel modeling; Workday, NetSuite, SAP, Oracle, Salesforce | **Quote-only** — third-party entry deals run **~$15,000–$50,000+/year** by seats and modules | **No free tier**; **30-day free trial** (full sandbox instance for one planning area, then quote-only) |
| **[Xero (Budget Manager & Analytics Plus)](https://xero.com)** | **~$15B+ market cap** (ASX: XRO; NZ$1.7B+ annual revenue) | 💠 Built-in **Budget Manager** for multi-period/departmental budgets and Budget vs. Actuals tracking, paired with **Analytics Plus** short-term cash flow forecasting. | Native Xero General Ledger, tracking categories, CSV budget import/export | **$27–$32/month** (Early/Starter, Budget Manager included); **$54–$59/month** (Standard) | **No free tier**; **30-day free trial** (unlimited user seats, full Budget Manager access) |
| **[Fathom (The Access Group)](https://fathomhq.com)** | **~$11B+ parent valuation** (acquired by The Access Group; 85,000+ businesses served) | 📊 Financial analysis, management reporting, multi-entity consolidation, and visual **three-way cash-flow forecasting**. | Direct sync with Xero, QuickBooks Online, MYOB, and Excel imports | **$53/month** Starter (1 company); **$275/month** Silver (up to 10 companies) | **No free tier**; **14-day free trial** (full three-way forecasting & consolidation, unlimited reports) |
| **[Pigment](https://pigment.com)** | **$1B+ valuation** ($395M+ raised, Series D unicorn) | 🦄 Next-generation enterprise business planning platform uniting FP&A, workforce, and sales capacity planning with real-time multi-dimensional modeling and Pigment AI. | Native web grids, Excel/Google Sheets connectors; NetSuite, SAP, Workday, Snowflake | **Quote-only** — platform fee + licenses; third-party median contract **$74,000/year** (range **$33,640–$168,100**); entry deployments **~$30,000–$50,000/year** | **No free tier**; **14-day free trial** (private workspace, no credit card, limited storage/AI credits, read-only after) |
| **[Vena Solutions](https://venasolutions.com)** | **$800M+ valuation** ($300M+ CAD raised; $100M+ ARR) | 📗 Complete Planning platform built around a **native Microsoft Excel interface** backed by a centralized OLAP cube, workflow approvals, and **Vena Copilot**. | Native Microsoft Excel + Power BI; NetSuite, Sage Intacct, Dynamics 365, QuickBooks | **Quote-only** — third-party median contract **$34,286/year** (range **$9,343–$73,500**) by seat type and modules | **No free tier and no self-serve trial**; demo / proof-of-concept only |
| **[Planful](https://planful.com)** | **~$800M+ valuation** (backed by Vector Capital; $150M+ ARR) | 📈 End-to-end cloud FP&A platform for continuous planning, financial close/consolidation, workforce budgeting, and AI-assisted anomaly detection (**Planful Predict**). | Web + Excel Spotlight add-in; NetSuite, Sage Intacct, SAP, Oracle, Dynamics | **Quote-only** — third-party median contract **$40,352/year** (range **$9,565–$69,031**) by users and modules | **No free tier and no free trial**; guided demo and self-guided platform tour only |
| **[Datarails](https://datarails.com)** | **~$350M+ valuation** ($105M+ raised, $70M Series C in 2026) | 🚀 FP&A platform for Excel-loving SMB/mid-market finance teams that automates ERP/CRM data consolidation into existing Excel models with **Genius AI** agents. | Native Excel spreadsheets + web dashboards; QuickBooks, Xero, NetSuite, Sage, HubSpot | **Quote-only** — third-party median contract **$33,300/year** (range **$16,200–$62,000**); mid-market deals **$35,000–$80,000/year**, enterprise **$100,000+** | **No free tier and no free trial**; demo built on sample financial models only |

---

## 🛠️ Open-Source GitHub Projects

Self-hostable, auditable alternatives to commercial FP&A suites — plus the Python/R forecasting libraries that power modern planning pipelines. Repositories are **sorted by GitHub_Stars (descending)**; the Stars_Badge beside each name links to that repository's stargazers page.

| Open-Source Project | ⭐ GitHub_Stars | What It Does | Stack / License |
|:---|:---:|:---|:---|
| **[Apache Superset](https://github.com/apache/superset)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white&label=%E2%AD%90)](https://github.com/apache/superset/stargazers) | 75.8k | 🧊 Self-hosted BI and SQL exploration layer used for budget vs. actual dashboards, variance drill-downs, and forecast-vs-plan reporting. | Python / Apache-2.0 |
| **[Odoo](https://github.com/odoo/odoo)** [![Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white&label=%E2%AD%90)](https://github.com/odoo/odoo/stargazers) | 56.3k | 🏭 Full ERP with a budgeting module: analytic budgets, cost-center plans, and committed/actual spend controls tied to accounting entries. | Python / LGPL-3.0 |
| **[Maybe Finance](https://github.com/maybe-finance/maybe)** [![Stars](https://img.shields.io/github/stars/maybe-finance/maybe?style=social&color=white&label=%E2%AD%90)](https://github.com/maybe-finance/maybe/stargazers) | 54.2k | 💎 Personal finance and net-worth platform with cash-flow forecasting, category budgets, and investment projections. | Ruby / AGPL-3.0 |
| **[Metabase](https://github.com/metabase/metabase)** [![Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white&label=%E2%AD%90)](https://github.com/metabase/metabase/stargazers) | 50.8k | 📊 No-SQL analytics tool for building budget-vs-actuals dashboards and alerting on forecast variance for non-technical finance users. | Clojure / AGPL-3.0 |
| **[ERPNext](https://github.com/frappe/erpnext)** [![Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white&label=%E2%AD%90)](https://github.com/frappe/erpnext/stargazers) | 41.8k | 🧾 Full ERP with budgeting and cost-center controls, monthly budget distribution, and expense-claim budget validation. | Python / GPL-3.0 |
| **[Actual Budget](https://github.com/actualbudget/actual)** [![Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white&label=%E2%AD%90)](https://github.com/actualbudget/actual/stargazers) | 30.6k | 🎯 Local-first, zero-based envelope budgeting with bank sync, schedules, and rule-based automation — the leading self-hosted YNAB alternative. | JavaScript / MIT |
| **[Firefly III](https://github.com/firefly-iii/firefly-iii)** [![Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white&label=%E2%AD%90)](https://github.com/firefly-iii/firefly-iii/stargazers) | 25.4k | 🔥 Self-hosted personal finance manager with budgets, budget limits, and recurring-transaction forecasts. | PHP / AGPL-3.0 |
| **[Meta Prophet](https://github.com/facebook/prophet)** [![Stars](https://img.shields.io/github/stars/facebook/prophet?style=social&color=white&label=%E2%AD%90)](https://github.com/facebook/prophet/stargazers) | 20.5k | 📈 Additive time-series forecasting with seasonality, holidays, and changepoints — the default engine for revenue and cash-flow projections. | Python / R, MIT |
| **[Akaunting](https://github.com/akaunting/akaunting)** [![Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white&label=%E2%AD%90)](https://github.com/akaunting/akaunting/stargazers) | 10.4k | 🧮 Small-business accounting with budgets, category planning, and budget-vs-actual reports in a self-hosted web app. | PHP / GPL-3.0 |
| **[sktime](https://github.com/sktime/sktime)** [![Stars](https://img.shields.io/github/stars/sktime/sktime?style=social&color=white&label=%E2%AD%90)](https://github.com/sktime/sktime/stargazers) | 10.1k | 🔁 Unified scikit-learn-style API for time-series forecasting, classification, and backtesting pipelines. | Python / BSD-3-Clause |
| **[Darts](https://github.com/unit8co/darts)** [![Stars](https://img.shields.io/github/stars/unit8co/darts?style=social&color=white&label=%E2%AD%90)](https://github.com/unit8co/darts/stargazers) | 9.6k | 🎛️ Forecast library with ARIMA, ETS, and deep-learning models behind one API, plus backtesting and probabilistic forecasts. | Python / Apache-2.0 |
| **[Dolibarr](https://github.com/Dolibarr/dolibarr)** [![Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white&label=%E2%AD%90)](https://github.com/Dolibarr/dolibarr/stargazers) | 7.9k | 🧩 ERP/CRM suite with project and expense budgets, margin tracking, and accounting exports for SMBs. | PHP / GPL-3.0 |
| **[Chronos Forecasting](https://github.com/amazon-science/chronos-forecasting)** [![Stars](https://img.shields.io/github/stars/amazon-science/chronos-forecasting?style=social&color=white&label=%E2%AD%90)](https://github.com/amazon-science/chronos-forecasting/stargazers) | 6.4k | 🤖 Pretrained foundation models for zero-shot probabilistic time-series forecasting. | Python / Apache-2.0 |
| **[StatsForecast](https://github.com/Nixtla/statsforecast)** [![Stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=social&color=white&label=%E2%AD%90)](https://github.com/Nixtla/statsforecast/stargazers) | 5.0k | ⚡ Fast, scalable ARIMA/ETS/Theta implementations for high-volume, cross-sectional financial forecasting. | Python / Apache-2.0 |
| **[GnuCash](https://github.com/Gnucash/gnucash)** [![Stars](https://img.shields.io/github/stars/Gnucash/gnucash?style=social&color=white&label=%E2%AD%90)](https://github.com/Gnucash/gnucash/stargazers) | 4.4k | 📚 Double-entry desktop accounting with budgeted transaction entry and budget reports for personal and small-business books. | C / GPL-2.0 |
| **[NeuralForecast](https://github.com/Nixtla/neuralforecast)** [![Stars](https://img.shields.io/github/stars/Nixtla/neuralforecast?style=social&color=white&label=%E2%AD%90)](https://github.com/Nixtla/neuralforecast/stargazers) | 4.3k | 🧠 Deep-learning forecasting models (NHITS, NBEATSx, TFT, PatchTST) with cross-validation and exogenous variables. | Python / Apache-2.0 |
| **[CausalImpact](https://github.com/google/CausalImpact)** [![Stars](https://img.shields.io/github/stars/google/CausalImpact?style=social&color=white&label=%E2%AD%90)](https://github.com/google/CausalImpact/stargazers) | 1.9k | 🧪 Bayesian structural time-series inference for measuring the lift of pricing, promo, and budget changes. | R / Apache-2.0 |
| **[Greykite](https://github.com/linkedin/greykite)** [![Stars](https://img.shields.io/github/stars/linkedin/greykite?style=social&color=white&label=%E2%AD%90)](https://github.com/linkedin/greykite/stargazers) | 1.9k | 🔭 LinkedIn's flexible, interpretable forecasting library (Silverkite) for business time series with seasonality and holidays. | Python / MIT |
| **[MLForecast](https://github.com/Nixtla/mlforecast)** [![Stars](https://img.shields.io/github/stars/Nixtla/mlforecast?style=social&color=white&label=%E2%AD%90)](https://github.com/Nixtla/mlforecast/stargazers) | 1.3k | 🪄 Scalable machine-learning forecasting with feature engineering, lag transforms, and recursive/direct strategies. | Python / Apache-2.0 |
| **[OpenBudgeteer](https://github.com/TheAxelander/OpenBudgeteer)** [![Stars](https://img.shields.io/github/stars/TheAxelander/OpenBudgeteer?style=social&color=white&label=%E2%AD%90)](https://github.com/TheAxelander/OpenBudgeteer/stargazers) | 977 | 🗂️ Self-hosted zero-based budgeting web app (bucket model) built for Docker deployments. | C# / Apache-2.0 |
| **[BudgetZero](https://github.com/budgetzero/budgetzero)** [![Stars](https://img.shields.io/github/stars/budgetzero/budgetzero?style=social&color=white&label=%E2%AD%90)](https://github.com/budgetzero/budgetzero/stargazers) | 656 | 🪙 Local-first, self-hosted budgeting app with envelope-style plans and multi-device sync. | Svelte / MIT |

---

## ❓ FAQ: Budgeting & Forecasting Software

**What is FP&A software?**
Financial Planning & Analysis (FP&A) software connects ERP/accounting actuals to driver-based budgets, rolling forecasts, and scenario models, so finance teams can report budget vs. actuals variance continuously instead of once a year.

**What is the best open-source budgeting app?**
**Actual Budget** (local-first envelope budgeting) and **Firefly III** (self-hosted personal finance with budget limits) lead the open-source space, while **ERPNext** and **Odoo** provide open-source ERP budgeting for businesses.

**Which forecasting library should I use for cash-flow and revenue projections?**
**Prophet** is the fastest starting point, **StatsForecast** and **MLForecast** scale to thousands of series, **NeuralForecast**, **Darts**, **sktime**, and **Chronos** cover deep-learning and probabilistic forecasting, and **CausalImpact** measures the lift of specific decisions.

**Is there a free FP&A tool?**
There is no permanent free tier among enterprise FP&A platforms. Vendor free trials are time-boxed — **30 days** for Workday Adaptive Planning, **14 days** for Pigment and Fathom, and **30 days** for Xero's Budget Manager — while open-source ledgers such as Actual Budget, Firefly III, and GnuCash are free forever to self-host.

**How much does FP&A software cost?**
Published-rate tools start around **$27–$53/month** (Xero Budget Manager, Fathom), while quote-only platforms land near **$34,000–$74,000/year** median by vendor (Vena, Datarails, Planful, Pigment).

---

## 💖 Support

Thank you for reading, starring, and sharing this list — every star, fork, and link-back helps more finance and engineering teams find these tools. 🙏

If this directory saved you time, please:

- ⭐ **Star** this repository — it is the single biggest help for discoverability.
- 🍴 **Fork** it and keep your own tailored copy of the budget/forecast stack.
- 🔗 **Share** it with your FP&A, accounting, or data team, or link to it from your blog or newsletter.
- 💬 **Open an issue or PR** with the tools we are missing.
- ☕ **Buy me a coffee** via the [GitHub Sponsors dashboard](https://github.com/sponsors/ishandutta2007).

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%98%95%20Buy%20me%20a%20coffee-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub"/></a>

---

## 🤝 How to Contribute

Contributions are welcome and appreciated! To add a project:

1. 🍴 Fork this repository.
2. ➕ Add your entry to the most relevant table, keeping the current sort order (**SaaS by company size**, **open source by GitHub_Stars**).
3. 📝 Use the format `**[Name](link)**` with a one-line description and, for SaaS, concrete pricing and free-tier details.
4. 🚀 Open a pull request describing what you added and why it belongs here.

Please keep entries actively maintained, genuinely about budgeting, forecasting, FP&A, or financial planning, and free of marketing copy.

---

## ⚖️ Disclaimer

This is a community-curated list, not professional financial advice. Prices, valuations, free-tier limits, and Stars_Counts change frequently and were verified in **December 2026**; always confirm with the vendor before purchasing. Trademarks and product names belong to their respective owners. Open-source projects are listed for discovery — review their licenses and security posture before self-hosting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Budgeting-Forecasting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Budgeting-Forecasting&type=date&legend=top-left)
