<div align="center">

# 📦 Supply Chain Case Study: Richard's Supply

**A food distributor's suppliers, products, customers and orders, analysed in MySQL.**

</div>

---

## 🧾 The data

Richard's Supply is a fictional food distributor with three years of orders (2012–2014).

| Table | Rows | What it holds |
|---|---|---|
| `Customer` | 91 | name, city, country |
| `Supplier` | 29 | company, contact, country |
| `Product` | 78 | name, supplier, list price, package, discontinued flag |
| `Orders` | 830 | date, customer, total amount |
| `OrderItem` | 2,155 | product, selling price and quantity in each order |


## 🗂️ Schema (ER Diagram)

```mermaid
erDiagram
    Customer ||--o{ Orders : places
    Orders ||--|{ OrderItem : contains
    Product ||--o{ OrderItem : "ordered in"
    Supplier ||--o{ Product : supplies

    Customer {
        int Id PK
        varchar FirstName
        varchar LastName
        varchar City
        varchar Country
        varchar Phone
    }
    Orders {
        int Id PK
        varchar OrderDate
        varchar OrderNumber
        int CustomerId FK
        decimal TotalAmount
    }
    OrderItem {
        int Id PK
        int OrderId FK
        int ProductId FK
        decimal UnitPrice
        int Quantity
    }
    Product {
        int Id PK
        varchar ProductName
        int SupplierId FK
        decimal UnitPrice
        varchar Package
        bit IsDiscontinued
    }
    Supplier {
        int Id PK
        varchar CompanyName
        varchar ContactName
        varchar ContactTitle
        varchar City
        varchar Country
        varchar Phone
        varchar Fax
    }
```

<sub>Generated from <code>1_DDL_Case Study.sql</code> and <code>3_Data Constraints.sql</code>. Note: <code>2_Data.sql</code> converts <code>OrderDate</code> to a date column.</sub>

## ✨ What the data says

- 📈 **2013** was the busiest year: 408 orders and about 6.58 lakh in sales.
- 🏭 The top three suppliers by revenue are **Aux joyeux ecclésiastiques**, **Plutzer Lebensmittelgroßmärkte** and **Gai pâturage**.
- 🏷️ Discounts (list price minus selling price) saved customers about **94,900** in total.
- 🛒 **88 customers** placed at least one order with more than 10 units.
- 🚫 70 of the 78 products are still active, and only 2 customers never ordered.

## 🪜 Questions by level

| Section | Focus |
|---|---|
| **A**: Level 1 | Basic reads, counts by country, active products, simple JOINs |
| **B**: Level 2 | Yearly revenue, top suppliers, previous order date with `LAG` |
| **C**: Level 3 | Big orders, self JOIN for customers in the same city |
| **D**: Level 4 | Discount savings, demand-based product picks, a combined customer–supplier list with `UNION`, and the UK's import dependence |

## 🚀 Run it

In MySQL, run the files in this order:

1. `1_DDL_Case Study.sql`: creates the database, tables and indexes
2. `2_Data.sql`: loads the data and converts `OrderDate` to a real date
3. `3_Data Constraints.sql`: adds the foreign keys
4. `SQL CASE STUDY.sql`: the questions with answers

The full question paper is in `SQL - Supply Chain Case Study.docx`.
