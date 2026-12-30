<div align="center">

# 🗄️ SQL Case Studies

**Four business case studies in MySQL 8.0 — from basic `SELECT`s up to CTEs, window functions, and relational schema design.**

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Case Studies](https://img.shields.io/badge/case%20studies-4-2ea043)
![Tables](https://img.shields.io/badge/tables-17-blue)
![Queries](https://img.shields.io/badge/queries-200%2B-success)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)

</div>

---

## 📊 At a glance

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sql_overview_dark.png"><img src="assets/sql_overview.png" width="95%" alt="SQL schema complexity and dataset size across case studies"></picture></p>

## 📂 Case studies

| Case study | Business question | Schema | Core SQL practised | ER Diagram |
|---|---|---|---|---|
| ☕ [**coffee-shop-analysis**](coffee-shop-analysis) | Who buys what, and which drinks drive revenue? | 4 tables · 2,552 rows | JOINs, `CASE` pivots, `RANK`, `LAG`, `NTILE`, moving avg | Image + Mermaid |
| 📦 [**supply-chain-analysis**](supply-chain-analysis) | How do suppliers, products, and customers connect? | 5 tables · 3,183 rows | Multi-table JOINs, self JOIN, subqueries, `LAG`, `UNION` | Mermaid |
| 👩‍💼 [**hr-analytics**](hr-analytics) | Salaries, departments, managers, and job history | 7 tables | Inner/outer/self JOINs, correlated subqueries | Mermaid + Workbench |
| 🏪 [**bigmart-sales-analysis**](bigmart-sales-analysis) | Which items and outlets drive total sales? | 1 table · 8,523 rows | `GROUP BY`/`HAVING`, CTEs, `NTILE`, manual Pearson `r` | Flat table |

Every folder ships its own data/DDL script so you can rebuild the schema and run every query locally.

## ✨ Selected findings

**Coffee shop (`Jan 2024`, ₹6.09 lakh revenue):**
- ☕ **Espresso** sells the most cups (**884**), while **Latte** earns the most revenue (**₹1.34 lakh**).
- 🤝 Top basket combo: **Espresso + Masala Chai**, ordered together **77 times**.
- 💰 Top **10%** of customers contribute **~17%** of total revenue.

**Supply chain (`2012–2014`):**
- 📈 **2013** peaked with **408 orders** and **~₹6.58 lakh** in sales.
- 🏭 Top supplier by revenue: **Aux joyeux ecclésiastiques**.
- 🏷️ Total discount savings: **~94,900** across active/discontinued products.

**Big Mart sales:**
- 🧮 Correlation (`MRP` vs sales) is implemented manually using `SUM`, `SQRT`, and `POW` since MySQL has no built-in `CORR()`.
- ⚠️ Multi-outlet items require aggregating per item (`SUM`) before ranking — avoiding row-level bias.

## 🪜 SQL progression

```mermaid
flowchart LR
    A[Basics<br/>SELECT · WHERE · DISTINCT] --> B[Aggregations<br/>GROUP BY · HAVING · CASE]
    B --> C[Joins<br/>INNER · LEFT · Self JOIN]
    C --> D[Subqueries & CTEs<br/>Correlated · WITH]
    D --> E[Window Functions<br/>RANK · LAG · NTILE · Moving Avg]
```

## 🚀 Run it yourself

```bash
git clone https://github.com/aviralmeharishi/SQL.git
cd SQL
```

Load the scripts in MySQL Workbench or the `mysql` CLI in this order:

| Folder | 1. Schema / Tables | 2. Data | 3. Analysis Queries |
|---|---|---|---|
| `coffee-shop-analysis` | `Coffee Shop Analysis table creation.sql` | `coffee_sales_data.sql` | `Coffee Shop Analysis.sql` |
| `supply-chain-analysis` | `1_DDL_Case Study.sql` | `2_Data.sql`, then `3_Data Constraints.sql` | `SQL CASE STUDY.sql` |
| `hr-analytics` | — | `Data/hr_*.sql` (`regions` → `countries` → `locations` → `jobs` → `departments` → `employees` → `job_history`) | `HR DATASET CASE STUDY.sql` |
| `bigmart-sales-analysis` | Import Kaggle CSV as `bigmart` | *(CSV imported via Wizard)* | `Bigmart Sales.sql` (check `Query Results.md`) |

---

<div align="center">

Made by <a href="https://github.com/aviralmeharishi">Aviral Meharishi</a> · More: <a href="https://github.com/aviralmeharishi/Data-Explorations">EDA projects</a> · <a href="https://github.com/aviralmeharishi/Machine-Learning">ML projects</a> · <a href="https://github.com/aviralmeharishi/Sentiment-Analysis">Union Budget NLP</a>

</div>
