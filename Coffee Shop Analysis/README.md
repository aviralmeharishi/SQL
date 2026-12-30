<div align="center">

# ☕ Coffee Shop Analysis

**44 business questions on one month of coffee shop sales, answered in MySQL.**

</div>

---

## 🧾 The data

A coffee chain sells six drinks across ten Indian cities. The data covers **January 2024**.

| Table | Rows | What it holds |
|---|---|---|
| `customers` | 300 | name, email, city, birth state, registration date |
| `products` | 6 | Espresso, Cappuccino, Latte, Filter Coffee, Masala Chai, Green Tea |
| `orders` | 751 | who ordered, when, and the bill amount |
| `orderdetails` | 1,495 | each item in an order: product, quantity, line total |

<p align="center"><img src="er_diagram.png" width="700" alt="ER diagram of the coffee shop database"></p>

<details>
<summary><b>View Mermaid schema (Day/Night adaptive)</b></summary>

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--|{ orderdetails : contains
    products ||--o{ orderdetails : "sold as"

    customers {
        int customer_id PK
        varchar first_name
        varchar last_name
        varchar email
        varchar contact_number
        varchar working_city
        varchar Birth_State
        date registration_date
    }
    products {
        int product_id PK
        varchar product_name
        varchar category
        decimal price
        int stock
    }
    orders {
        int order_id PK
        int customer_id FK
        date order_date
        int region_id
        decimal total_amount
    }
    orderdetails {
        int order_detail_id PK
        int order_id FK
        int product_id FK
        int quantity
        int Retail_Price
    }
```

<sub>Generated from <code>Coffee Shop Analysis table creation.sql</code>.</sub>
</details>

## ✨ What the data says

| | |
|---|---|
| 💰 **Revenue** | ₹6,08,900 from 751 orders, an average of **₹811 per order** |
| 🥇 **Most cups sold** | Espresso: 884 cups |
| 💸 **Most money made** | Latte: ₹1,34,470, because it's the priciest drink |
| 🤝 **Favourite combo** | Espresso + Masala Chai, together in **77 orders** |
| 🍵 **Beverage vs tea** | Coffee drinks bring in ₹4.51 lakh, about three-quarters of the sales |
| 🏙️ **Biggest city** | Hyderabad, with 43 customers |
| 👑 **Top customers** | The top 10% of customers bring in about 17% of the revenue |

## 🪜 Questions by level

| Level | Questions | Focus |
|---|---|---|
| 🌱 Beginner | 1–10 | `SELECT`, `WHERE`, `ORDER BY`, simple counts |
| 🚶 Rookie | 11–25 | JOINs, `GROUP BY` / `HAVING`, basic subqueries, date functions |
| 🏃 Intermediate | 26–39 | `RANK`, `LAG`, `CASE` pivots, `NOT EXISTS`, running totals |
| 🧠 Master | 40–44 | CTEs, `NTILE`, 7-day moving average, product pairs (self JOIN) |

## 🚀 Run it

In MySQL, run these three files in order:

1. `Coffee Shop Analysis table creation.sql`: creates the `coffee` database and its tables
2. `coffee_sales_data.sql`: loads the data
3. `Coffee Shop Analysis.sql`: the 44 questions with answers (key results are noted in comments)

> [!NOTE]
> In `orderdetails`, `Retail_Price` is already the **line total** (quantity × price), so don't multiply it by quantity again.
