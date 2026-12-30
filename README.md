<div align="center">

# 🗄️ SQL Case Studies

**Four business case studies in MySQL, from basic SELECTs up to window functions and CTEs.**

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Queries](https://img.shields.io/badge/queries-200%2B-success)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)

</div>

---

## 📂 What's inside

| Case study | Business question | Tables | What it practises |
|---|---|---|---|
| ☕ [**Coffee Shop Analysis**](Coffee%20Shop%20Analysis) | Who buys what, and which products sell best? | 4 tables, 2,552 rows | JOINs, CASE pivots, `RANK`, `LAG`, `NTILE`, rolling averages |
| 📦 [**Supply Chain Case Study**](Supply%20Chain%20Case%20Study) | How do suppliers, products and customers connect for a food distributor? | 5 tables, 3,100+ rows | Multi-table JOINs, subqueries, `LAG`, UNION |
| 👩‍💼 [**HR Dataset Case Study**](HR%20DATASET%20CASE%20STUDY) | Salaries, departments and job history | 7 tables | JOINs and subqueries |
| 🏪 [**Bigmart Sales Case Study**](Bigmart%20Sales%20Case%20Study) | Which items and outlets drive sales? | 1 table, 8,523 rows | GROUP BY / HAVING, CTEs, `NTILE`, outlet totals vs average |

Every multi-table case study includes a native **Mermaid ER diagram** (built from its exact `.sql` DDL and foreign keys), plus its data script so you can rebuild the database and run every query yourself.

## ✨ A few findings

**Coffee shop (Jan 2024, ₹6.09 lakh revenue):**
- ☕ **Espresso** sells the most cups (884), but **Latte** brings in the most money (₹1.34 lakh).
- 🤝 The most common combo is **Espresso + Masala Chai**, bought together in 77 orders.
- 💰 The top 10% of customers bring in about **17%** of the revenue.

**Supply chain (2012–2014):**
- 📈 **2013** was the best year, with 408 orders and about 6.58 lakh in sales.
- 🏭 The top supplier by revenue is **Aux joyeux ecclésiastiques**.
- 🏷️ Discounts saved customers about **94,900** in total.

## 🚀 Run it yourself

```bash
git clone https://github.com/aviralmeharishi/SQL.git
cd SQL
```

Then, in MySQL (Workbench or the command line), run the scripts in this order:

| Case study | 1. Tables | 2. Data | 3. Queries |
|---|---|---|---|
| Coffee Shop | `Coffee Shop Analysis table creation.sql` | `coffee_sales_data.sql` | `Coffee Shop Analysis.sql` |
| Supply Chain | `1_DDL_Case Study.sql` | `2_Data.sql`, then `3_Data Constraints.sql` | `SQL CASE STUDY.sql` |
| HR | — | `Data/hr_*.sql` (regions → countries → locations → jobs → departments → employees → job_history) | `HR DATASET CASE STUDY.sql` |

## 🧰 SQL covered

`SELECT` · `WHERE` · `GROUP BY` / `HAVING` · `INNER` / `LEFT` / `RIGHT` / self JOINs · subqueries and correlated subqueries · CTEs · `CASE` pivots · window functions (`RANK`, `ROW_NUMBER`, `LAG`, `NTILE`, running and moving totals) · date functions · `UNION`

---

<div align="center">
Made by <a href="https://github.com/aviralmeharishi">Aviral Meharishi</a>
</div>
