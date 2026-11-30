# SQL Practice Datasets

This folder is the central location for datasets used by the SQL practice scripts in this repository.

## Dataset Theme

The practice repository describes an **e-commerce database** structure. Store each table's data in a separate CSV file so it can be imported into MySQL, PostgreSQL, SQLite, or another compatible database.

## Tables and Purpose

| CSV file | Database table | Purpose |
|---|---|---|
| `customers.csv` | `customers` | Customer information |
| `products.csv` | `products` | Product catalogue and pricing |
| `orders.csv` | `orders` | Orders placed by customers |
| `order_items.csv` | `order_items` | Products and quantities included in each order |

## Relationships

- One customer can place many orders: `customers.customer_id` → `orders.customer_id`.
- One order can contain many order items: `orders.order_id` → `order_items.order_id`.
- One product can appear in many order items: `products.product_id` → `order_items.product_id`.

## File Guidelines

- Store one table per CSV file.
- Use the first row for column headers.
- Keep column names consistent with the SQL queries.
- Use matching IDs for primary-key and foreign-key relationships.
- Do not upload passwords, personal information, or other sensitive data.

## Current Status

This folder is ready for dataset files. The CSV names above describe the intended practice schema; they do not mean that those CSV files have already been uploaded.

## Loading Data

1. Create the corresponding tables in your SQL database.
2. Import each CSV into its matching table.
3. Confirm that column names and data types match your table definitions.
4. Run the SQL practice scripts from the repository root.
