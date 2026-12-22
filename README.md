# Enterprise BI | Bookstore Sales Analytics (SSAS & SSRS)

> End-to-end on-premises Business Intelligence solution built with Microsoft SQL Server, SSAS Tabular, and SSRS paginated reporting for Bookstore operations.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Repository Structure](#-repository-structure)
- [Data Architecture & Semantic Layer](#-data-architecture--semantic-layer)
- [Model & Report Preview](#-model--report-preview)
  - [1. SSAS Tabular Data Grid](#1-ssas-tabular-data-grid)
  - [2. SSAS Measures & KPIs](#2-ssas-measures--kpis)
  - [3. Branch & Regional Performance Report](#3-branch--regional-performance-report)
  - [4. Customer Sales Report](#4-customer-sales-report)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Tech Stack](#-tech-stack)
- [Connect with Me](#-connect-with-me)

---

## 🚀 Project Overview
**Enterprise-SSAS-SSRS-BI-Solution** is a full-lifecycle enterprise BI project designed around a Bookstore OLTP/analytics dataset (`Bookstore_OLTP`). It covers database schema provisioning, a Tabular semantic model (`Model.bim`) with DAX measures, and paginated operational reports built in SSRS to monitor sales volume, profitability, branch margins, and customer contribution.

---

## 🗂️ Repository Structure
* `DataBase & Sql Scripts/` — Ordered DDL/DML scripts (`01_create_schemas.sql` through `05_insert_dimdate.sql`) and `Bookstore_OLTP`.
* `SSAS(Tabular)/` — Tabular solution (`TabularProject1.sln`, `TabularProject1.smproj`), `Model.bim`, and environment settings files.
* `SSRS/` — Reporting Services solution (`Report Project.sln`, `Report Project.rptproj`) and `.rdl` definitions (`Report1.rdl`, `Report2.rdl`).
* `Screenshots/` — Visual captures of the Tabular model, DAX measures, and SSRS report outputs.

---

## 🗄️ Data Architecture & Semantic Layer
The solution follows a layered SQL Server → SSAS Tabular → SSRS reporting flow:
* **Relational & Analytical Layer:** Schemas, tables, indexes, views, and a `DimDate` population script (`01`–`05` SQL scripts) supporting sales transactions (`SalesID`, `Quantity`, `UnitPrice`, `Discount`, `CostAmount`) and entities (`Product`, `Customer`, `Branch`, `Date`).
* **Semantic Layer (SSAS Tabular):** Centralized DAX calculations inside `Model.bim` so SSRS reports consume consistent business definitions rather than duplicating logic.
* **Presentation Layer (SSRS):** Parameterized/paginated reports combining tabular grids, conditional margin indicators, and executive charts.

---

## 📸 Model & Report Preview

### 1. SSAS Tabular Data Grid
Sample fact rows and model-level summary totals inside `Model.bim`:

![SSAS Tabular Grid](SSRS/Screenshots/SSAS_Tabular_Screen.png)

### 2. SSAS Measures & KPIs
Measures organized in the Tabular model (`Total Sales`, `Total Cost`, `Gross Profit`, `Margin %`, `Orders`, `Avg Price`, `Distinct Customers`, `Distinct Products`, `Total Qty`):

![SSAS Measures](SSRS/Screenshots/SSAS_Measures.png)

### 3. Branch & Regional Performance Report
Regional and branch breakdown comparing revenue, gross profit, margin percentage, and top-performing branches:

![Branch Report](SSRS/Screenshots/Branch_Reportt.png)

### 4. Customer Sales Report
Ranking top customers by total sales volume:

![Customers Report](SSRS/Screenshots/Customers_Report.png)

---

## 📊 Key Performance Indicators (KPIs)
* **Total Sales & Gross Profit:** Tracking top-line revenue (`154,287.84` in sample view) and gross profit (`46,277.99` in sample view).
* **Total Cost & Margin %:** Monitoring cost of goods (`108,009.85` in sample view) and profitability margins (`~29.99%`–`30.00%` in sample view).
* **Order & Volume Metrics:** `Orders` (`15,396`), `Total Qty` (`15,396`), and `Avg Price` (`10.02`).
* **Customer & Catalog Reach:** `Distinct Customers` (`1,743`) and `Distinct Products` (`9,574`).

---

## 🛠️ Tech Stack
* **Microsoft SQL Server (T-SQL):** Schemas, tables, indexes, views, and calendar dimension scripts.
* **SSAS Tabular (DAX):** Semantic modeling and centralized KPI measures (`Model.bim`).
* **SSRS (`.rdl`):** Enterprise paginated reports and visual summaries.
* **Visual Studio (SSDT) & Git/GitHub:** Project authoring, solution management, and version control.

---

## 📞 Connect with Me
* **GitHub:** [Mamdo0uh](https://github.com/Mamdo0uh)
* **LinkedIn:** [Mohammed_Mamdouh](https://www.linkedin.com/in/mohammed-mamdouh-986976224/)
* **Email:** [your.email@example.com](mailto:your.email@example.com)
* **Portfolio / Website:** [https://your-portfolio-link.com](https://your-portfolio-link.com)
