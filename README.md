# Awesome-Budgeting-Forecasting

# Top Budgeting, Forecasting & FP&A Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Budgeting & Forecasting

> 🌟 A curated directory of leading enterprise FP&A platforms, Excel-native financial modeling suites, cash-flow forecasting tools, open-source envelope budgeting apps, self-hosted ERP budget engines, and time-series forecasting libraries for **Driver-Based Planning**, **Rolling Forecasts**, and **Cash Flow Modeling**.

---

## 📌 Overview

As CFOs, finance teams, and business operators move from static annual spreadsheets to continuous rolling forecasts, scenario modeling, and real-time budget-vs-actuals variance analysis, **Budgeting & Forecasting Software (FP&A)** connects ERP/accounting actuals with operational headcount, revenue, and cash-flow drivers.

This repository tracks the end-to-end budgeting, forecasting, and financial planning stack:
- ☁️ **SaaS / Hosted Platforms**: Enterprise & next-gen FP&A platforms (**Workday Adaptive Planning**, **Pigment**, **Planful**), Excel-native FP&A suites (**Vena**, **Datarails**, **Cube**), driver-based SMB planning (**Jirav**), and cash-flow & financial intelligence tools (**Xero Budget Manager**, **Fathom**, **Float**).
- 🛠️ **Open-Source GitHub Projects**: Local-first & self-hosted personal/team budgeting platforms (**Actual Budget**, **Firefly III**, **Maybe Finance**, **GnuCash**, **Budgets**), ERP budgeting & cost-center suites (**ERPNext**, **Odoo**, **Akaunting**, **Dolibarr**), open-source OLAP/planning engines (**Jedox/Palo heritage**, **Apache Superset**, **Metabase**), and programmatic time-series & financial forecasting libraries (**Prophet**, **NeuralForecast**, **StatsForecast**, **Darts**, **Chronos**, **causalimpact**).
- 📑 **Financial Modeling & Planning Standards**: Multi-dimensional OLAP cubes (`MDX / XMLA`), three-statement financial modeling (`P&L`, `Balance Sheet`, `Cash Flow Statement`), and statistical forecasting pipelines (`ETS`, `ARIMA`, `Prophet`, `Foundation Time-Series Models`).

---

## 📑 Table of Contents

- [💡 What is Budgeting & Forecasting Software?](#-what-is-budgeting--forecasting-software)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Budgeting & Forecasting Software?

| Category / Layer | Modeling Architecture | Primary Focus |
|:---|:---|:---|
| **Enterprise & Multi-Dimensional FP&A** | Cloud OLAP Modeling Engine + ERP Sync | 🏢 Driver-based headcount, revenue, and OpEx planning, multi-entity consolidation, what-if scenario modeling, and rolling forecasts (`Adaptive Planning`, `Pigment`, `Planful`). |
| **Excel-Native FP&A & SMB Cash Flow** | Two-Way Excel Sync or Direct Ledger API | 📊 Keeping native Excel spreadsheets as the front-end UI backed by a centralized database (`Vena`, `Datarails`, `Cube`) or automating 13-week cash-flow forecasts (`Float`, `Fathom`). |
| **Open-Source Budgeting & Time-Series ML** | Self-Hosted Ledgers + Statistical/AI Forecasting | 🛠️ Zero-based envelope budgeting (`Actual Budget`), ERP budget controls (`ERPNext`), and Python time-series forecasting (`Prophet`, `StatsForecast`, `Darts`). |

---

## 📊 Sector Overview & Market Dynamics

> The global Financial Planning & Analysis (FP&A) and corporate budgeting software market exceeds **$6.5 billion** annually and is experiencing rapid modernization driven by **AI-assisted variance commentary**, **real-time ERP/HRIS data integration**, and **multi-scenario cash runway modeling**. Enterprise organizations rely on **Workday Adaptive Planning**, **Pigment**, and **Planful**; mid-market finance teams favor Excel-connected platforms (**Datarails**, **Vena**, **Cube**) or driver-based **Jirav**; and SMBs use **Xero Budget Manager**, **Fathom**, and **Float**—while open-source communities actively build on **Actual Budget**, **Firefly III**, **ERPNext**, and **Prophet**.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS platforms for corporate FP&A, budgeting, scenario planning, and cash-flow forecasting. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Modeling & ERP Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Workday Adaptive Planning](https://workday.com)** | **~$65B+ Parent Market Cap** (NASDAQ: WDAY; $8B+ Workday annual revenue) | 🔵 Enterprise cloud FP&A leader powered by **Elastic Hypercube Technology** for driver-based budgeting, workforce planning, scenario modeling, and consolidation. | Multi-dimensional web & Excel modeling; Workday, NetSuite, SAP, Oracle, Salesforce | **Custom enterprise pricing** (Typically **~$15,000–$50,000+/year** based on seats and modules) | **No permanent free tier**; interactive product tour & guided enterprise demo |
| **[Xero (Budget Manager & Analytics Plus)](https://xero.com)** | **~$15B+ Market Cap** (ASX: XRO; NZ$1.7B+ annual revenue) | 💠 Built-in **Budget Manager** for creating multi-period/departmental budgets and tracking Budget vs. Actuals, paired with **Analytics Plus** short-term cash flow forecasting. | Native Xero General Ledger, tracking categories, CSV budget import/export | **$27–$32/month** (Early/Starter includes Budget Manager); **$54–$59/month** (Standard) | **30-day free trial** with unlimited user seats and full Budget Manager access |
| **[Pigment](https://pigment.com)** | **$1B+ Valuation** ($395M+ raised, Series D unicorn) | 🦄 Next-generation enterprise business planning platform uniting FP&A, workforce, and sales capacity planning with real-time multi-dimensional modeling and Pigment AI. | Native web grids, Excel/Google Sheets connectors; NetSuite, SAP, Workday, Snowflake | **Custom enterprise pricing** (Typically **~$30,000–$100,000+/year** scoped by builders & viewers) | **No permanent free tier**; tailored interactive modeling demo upon inquiry |
| **[Planful](https://planful.com)** | **~$800M+ Valuation** (Backed by Vector Capital; $150M+ ARR) | 📈 End-to-end cloud FP&A platform for continuous planning, financial close/consolidation, workforce budgeting, and AI-assisted anomaly detection (**Planful Predict**). | Web + Excel Spotlight add-in; NetSuite, Sage Intacct, SAP, Oracle, Dynamics | **Custom enterprise pricing** (Starts **~$20,000–$40,000+/year** based on users and modules) | **No permanent free tier**; guided demo & self-guided platform tour |
| **[Vena Solutions](https://venasolutions.com)** | **$800M+ Valuation** ($300M+ CAD raised; $100M+ ARR) | 📗 Complete Planning platform built around a **native Microsoft Excel interface** backed by a centralized OLAP cube database, workflow approvals, and **Vena Copilot**. | Native Microsoft Excel + Power BI; NetSuite, Sage Intacct, Dynamics 365, QuickBooks | **Custom mid-market/enterprise pricing** (Starts **~$15,000–$30,000+/year** by license tier) | **No permanent free tier**; tailored Excel-integrated FP&A demo upon request |
| **[Datarails](https://datarails.com)** | **~$350M+ Valuation** ($105M+ raised, Series B+) | 🚀 FP&A platform built for Excel-loving SMB/mid-market finance teams that automates data consolidation from ERPs/CRMs into existing Excel models with **Genius AI**. | Native Excel spreadsheets + web dashboards; QuickBooks, Xero, NetSuite, Sage, HubSpot | **Custom pricing** (Starts **~$18,000–$24,000/year** based on data sources and users) | **No permanent free tier**; custom demo using sample financial models |
| **[Fathom (The Access Group)](https://fathomhq.com)** | **~$11B+ Parent Valuation** (Acquired by The Access Group; global B2B software leader) | 📊 Financial analysis, management reporting, multi-entity consolidation, and visual **three-way cash-flow forecasting** platform trusted by 85,000+ businesses and advisors. | Direct sync with Xero, QuickBooks Online, MYOB, and Excel imports | **$53/month** (Starter for 1 company); **$275/month** (Silver for up to 10 companies) | **14-day free trial** with full access to three-way forecasting & consolidation |
