<div align="center">

# 🏪 Big Mart Sales Case Study

**50 questions on one year of Big Mart item and outlet sales, answered in MySQL.**

</div>

---

## 🧾 The data

The public Big Mart Sales dataset: one table, `bigmart`, with **8,523 rows**. Each row is one item at one outlet with its sales.

| | |
|---|---|
| 🛒 Items | 1,559 unique items across 16 item types |
| 🏬 Outlets | 10 outlets of 4 types, in 3 location tiers |
| 📏 Columns | item weight, fat content, visibility, type and MRP; outlet size, location, type and opening year; item outlet sales |
| ⚠️ Gaps | 2,410 rows have no outlet size, some items have no weight, 526 rows show zero visibility |

<p align="center"><img src="https://github.com/user-attachments/assets/85f511f6-8ee2-4f88-90ee-cf237a492d38" width="420" alt="Columns of the bigmart table"></p>

## 🪜 Questions by level

| Level | Questions | Focus |
|---|---|---|
| 🌱 Easy | 1–10 | counts, `DISTINCT`, `WHERE`, missing values |
| 🚶 Medium | 11–25 | `GROUP BY`, `HAVING`, subqueries against the average |
| 🧠 Hard | 26–50 | CTEs, `NTILE`, correlation by hand, outlet totals vs the average outlet, percentage share |

Expected output for every query is in [Query Results.md](Query%20Results.md).

## 💡 Things worth noticing

- An item is listed in many outlets, so "best-selling item" needs `SUM` per item first (Q38–39), not a rank on single rows.
- "Outlets below the average" means comparing each outlet's total with the **average outlet total** (Q33, Q50), not with the average row.
- MRP vs sales correlation (Q37) is written out with `SUM`, `SQRT` and `POW`, since MySQL has no `CORR` function.

## 🚀 Run it

1. Download the Big Mart Sales CSV (it's on Kaggle as "Big Mart Sales").
2. Import it into MySQL as a table named `bigmart` (Table Data Import Wizard works).
3. Run `Bigmart Sales.sql` and compare with `Query Results.md`.

## 📂 Files

| File | What it is |
|---|---|
| `Bigmart Sales.sql` | All 50 queries, each under its question |
| `Query Results.md` | Rows or value each query returns |
