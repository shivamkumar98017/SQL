<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" alt="SQL" width="120">
</p>

<h1 align="center">SQL Practice</h1>

<p align="center">
  <b>A structured practice repository for developing proficiency in SQL</b><br>
  Focused on analytical queries used in data analysis, BI & technical interviews
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-MySQL%20%7C%20PostgreSQL%20%7C%20SQLite-4479A1?logo=mysql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success" alt="Level">
  <img src="https://img.shields.io/badge/Focus-Analytical%20Queries-blue" alt="Focus">
  <img src="https://img.shields.io/badge/Step-03%20of%2005-blueviolet" alt="Step">
</p>

---

### 📚 Recommended Learning Path

Follow this exact sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| 02 | [Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations) | Intermediate + Advanced Python |
| **03** | **[SQL Practice](https://github.com/shivamkumar98017/SQL)** ← **You are here** | Analytical SQL queries |
| 04 | [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground) | Numerical computing with NumPy |
| 05 | [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) | Data Analysis & Exploratory Data Analysis |

> Complete both Python repositories first, then finish SQL before moving to NumPy.

---

## Overview

This repository contains carefully organized SQL scripts covering foundational to intermediate concepts. The material is designed to build practical query-writing skills suitable for:

- Data analysis roles
- Academic projects involving databases
- Technical interviews

Queries are written in a style compatible with major relational databases (MySQL, PostgreSQL, SQLite) and focus on real-world analytical patterns.

---

## Learning Objectives

By completing this repository, a learner will be able to:

- Write precise `SELECT` queries with appropriate filtering
- Perform aggregations and grouping operations
- Apply multi-table JOINs effectively (INNER, LEFT, RIGHT)
- Use the `HAVING` clause and conditional logic in SQL
- Apply Window Functions for advanced analytical tasks
- Solve business-oriented analytical problems using SQL

---

## Topics Covered

| # | Topic | File |
|---|-------|------|
| 01 | SELECT Statement | `01_select.sql` |
| 02 | Filtering with WHERE | `02_filtering_where.sql` |
| 03 | SUM & COUNT | `03_sum_count.sql` |
| 04 | Aggregate Functions + GROUP BY | `04_aggregate_groupby.sql` |
| 05 | GROUP BY | `05_groupby.sql` |
| 06 | ORDER BY | `06_orderby.sql` |
| 07 | HAVING Clause | `07_having.sql` |
| 08–10 | Practice Sets | `08_practice_01.sql` – `10_practice_03.sql` |
| 11 | IN Operator | `11_in_operator.sql` |
| 12 | INNER JOIN | `12_inner_join.sql` |
| 13 | LEFT & RIGHT JOIN | `13_left_right_join.sql` |
| 14–16 | Additional Practice | `14_practice_04.sql` – `16_practice_05.sql` |
| 17–18 | Window Functions | `17_window_functions_01.sql` – `18_window_functions_02.sql` |

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/shivamkumar98017/SQL.git
   cd SQL
   ```
2. Open the `.sql` files in any SQL client (MySQL Workbench, DBeaver, pgAdmin, etc.) or notebook environment.
3. Execute queries against a compatible database.
4. Use the CSV files in [`datasets/`](datasets/) to load the practice data into your SQL database.

### Dataset Structure

The repository uses an e-commerce-style relational dataset. The intended tables include:

| Table | Purpose |
|---|---|
| `customers` | Customer details |
| `products` | Product catalogue and prices |
| `orders` | Customer order records |
| `order_items` | Products, quantities, and prices within each order |

See [`datasets/README.md`](datasets/README.md) for the dataset folder guide and table relationships.

> **Note:** The SQL scripts may use a schema prefix such as `e1.` (for example, `e1.customers`). Create or select the matching schema, or remove/replace the prefix for your database.

---

## Prerequisites

- Basic understanding of relational databases
- Familiarity with tables, rows, and columns

> Recommended: Complete **Python Essentials** + **Python for AI/ML Foundations** first.

---

## Tech Stack

- **SQL** (MySQL / PostgreSQL / SQLite compatible)
- Focus on analytical and business-intelligence style queries

---

## Why This Repository Matters

SQL remains one of the most important skills for data and ML roles. This repository shows deliberate practice from basic queries all the way to **Window Functions** — a topic that many students skip but is highly valued in academia and industry.

A teacher can clearly see:
- Structured progression from SELECT to advanced analytics
- Multiple independent practice sets
- Exposure to JOINs and Window Functions

---

## Learning Map

```mermaid
flowchart TD
 A["SELECT & WHERE"] --> B["Sorting & Filtering"]
 B --> C["Aggregations"]
 C --> D["GROUP BY & HAVING"]
 D --> E["JOINs"]
 E --> F["Subqueries & Business Analysis"]
 F --> G["Window Functions"]
```

## What I Practised & Learned

The practice SQL scripts apply query-writing skills to an e-commerce dataset and business-style questions. They demonstrate practice with:

- Filtering rows with `WHERE`, including status, price, and transaction conditions.
- Summarising data with `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`.
- Grouping records by supplier, product, category, warehouse, payment method, customer, employee, and city using `GROUP BY`.
- Filtering grouped results with `HAVING`, sorting with `ORDER BY`, and limiting results with `LIMIT`.
- Comparing product MRP and selling prices, and calculating discount amounts and percentages.
- Calculating sales quantities, revenue, inventory levels, payment summaries, and order statistics.
- Using subqueries to compare values against overall and category-level averages, and to identify highest or top-priced products.
- Combining customers, orders, order items, products, categories, warehouses, and employees with joins.
- Preserving unmatched warehouse records with `LEFT JOIN` and handling missing totals with `COALESCE`.
- Applying conditional logic with `CASE WHEN` and practising multi-step business reporting.
- Working with analytical SQL patterns that lead into the repository's Window Functions modules.

These are skills demonstrated by the practice scripts; the repository's numbered topic files and window-function notebooks provide the broader learning sequence.

## Author

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/318993960?v=4" width="120" height="120" style="border-radius: 50%; border: 3px solid #e1e4e8;" alt="Shivam Kumar"/>
</p>

<p align="center">
  <b>Shivam Kumar</b><br>
  AI/ML Engineer • Cybersecurity Enthusiast<br>
  Motihari, Bihar
</p>

<p align="center">
  <a href="https://github.com/shivamkumar98017">GitHub</a> •
  <a href="https://www.instagram.com/shivamkumar98017/">Instagram</a> •
  <a href="https://www.linkedin.com/in/shivam-kumar-b24677431/">LinkedIn</a> •
  <a href="https://x.com/shivamk344007">X</a> •
  <a href="mailto:shivamk34442@gmail.com">Email</a>
</p>


## Query Workflow

Use this repository as a practical SQL workbook:

1. Start with the numbered scripts and keep the sequence intact.
2. Read the comments and inspect the table/column names before running a query.
3. Execute a query, inspect its result, then change filters, grouping columns, or sort order.
4. Re-solve the practice questions without looking at earlier examples.
5. Compare equivalent approaches where possible (for example, filtering before vs. after aggregation).

### Skills Demonstrated

- Querying and filtering relational data
- Aggregation and grouped reporting
- Combining related tables with joins
- Conditional logic and analytical window functions
- Translating business questions into SQL queries

### Related Repositories

Continue the data workflow with [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground), [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice), and [Feature Engineering](https://github.com/shivamkumar98017/Feature-Engineering).

> **Compatibility note:** Run scripts against a database schema that matches the table names and syntax used in each file. Some examples use a schema prefix; adjust it to your local database when needed.
