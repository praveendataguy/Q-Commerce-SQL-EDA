# Q-Commerce Product & Inventory Analysis (PostgreSQL)

A SQL exploratory data analysis (EDA) of a quick-commerce product catalogue, modelled on the Zepto app. The project loads a single product and inventory table into PostgreSQL, checks its quality, cleans it, and answers eight business questions about pricing, discounts, stock, and inventory value.

[![Database: PostgreSQL](https://img.shields.io/badge/database-PostgreSQL-336791.svg)](https://www.postgresql.org/)

---

## Table of contents

- [What it covers](#what-it-covers)
- [Repository layout](#repository-layout)
- [The dataset](#the-dataset)
- [Quick start](#quick-start)
- [Script walkthrough](#script-walkthrough)
- [Business questions](#business-questions)
- [Cleaning notes and pitfalls](#cleaning-notes-and-pitfalls)
- [Known limitations](#known-limitations)
- [License](#license)

---

## What it covers

| Stage | What happens |
|---|---|
| **1. Schema** | Creates the `zepto` table with a primary key and typed columns |
| **2. EDA** | Row count, sample rows, null checks, category list, in-stock vs. out-of-stock counts, duplicate product names |
| **3. Cleaning** | Removes products with a zero MRP and converts prices from paise to rupees |
| **4. Insights** | Eight queries on discounts, stock, revenue, unit price, weight bands and inventory weight |

## Repository layout

```
.
├── README.md                    This file
├── Script/
│   └── Q-commerce_EDA.sql       Schema, EDA, cleaning and business queries
└── data/
    └── zepto_v2.csv             Product and inventory data (3,732 rows)
```

## The dataset

`data/zepto_v2.csv` has one row per product. The file starts with a UTF-8 byte-order mark, so open it as UTF-8.

| Column | Type in table | Meaning |
|---|---|---|
| `Category` | `VARCHAR(120)` | Product category, such as *Fruits & Vegetables* |
| `name` | `VARCHAR(150)`, not null | Product name |
| `mrp` | `NUMERIC(8,2)` | Maximum retail price, in **paise** in the raw file |
| `discountPercent` | `NUMERIC(5,2)` | Discount offered, in percent |
| `availableQuantity` | `INTEGER` | Units currently available |
| `discountedSellingPrice` | `NUMERIC(8,2)` | Selling price after discount, in **paise** in the raw file |
| `weightInGms` | `INTEGER` | Product weight in grams |
| `outOfStock` | `BOOLEAN` | `TRUE` if the product is out of stock |
| `quantity` | `INTEGER` | Stock count from the source system |

The table also has a `sku_id` primary key, generated automatically with `SERIAL`.

## Quick start

You need PostgreSQL and a client such as `psql`, pgAdmin or DBeaver. The script is written for PostgreSQL. It has not been tested on other database engines.

**1. Create the table and load the CSV.** Run the schema section (section 1) of the script first. Then load the CSV with this command in `psql`, from the repository root:

```sql
\copy zepto (category, name, mrp, discountPercent, availableQuantity, discountedSellingPrice, weightInGms, outOfStock, quantity) FROM 'data/zepto_v2.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
```

In pgAdmin or DBeaver, use the import tool on the `zepto` table and map the columns by name.

**2. Run the rest of the script in order.** Run sections 2 to 4 in sequence. The cleaning step in section 3 changes the data, so run it once per load. See [Cleaning notes](#cleaning-notes-and-pitfalls).

## Script walkthrough

`Script/Q-commerce_EDA.sql` runs in four sections.

**1. Schema creation.** Drops and recreates the `zepto` table.

**2. Data exploration.** Counts rows, shows ten sample rows, checks for nulls in every column except `sku_id`, lists the distinct categories, counts in-stock and out-of-stock products, and lists product names that appear more than once.

**3. Data cleaning.**
- Shows products where `mrp` or `discountedSellingPrice` is 0.
- Deletes products where `mrp` is 0. Products with a zero selling price but a non-zero MRP are shown in the check but not deleted.
- Divides `mrp` and `discountedSellingPrice` by 100 to convert paise to rupees.

**4. Business insights.** Eight queries, listed below.

## Business questions

| # | Question | Logic |
|---|---|---|
| Q1 | Top 10 best-value products | Highest `discountPercent` |
| Q2 | High-value products that are out of stock | `outOfStock = TRUE` and `mrp > 300` |
| Q3 | Estimated revenue by category | Sum of `discountedSellingPrice × availableQuantity`, grouped by category |
| Q4 | Premium products with little discount | `mrp > 500` and `discountPercent < 10` |
| Q5 | Top 5 categories by average discount | Average `discountPercent`, rounded to 2 decimal places |
| Q6 | Price per gram for items over 100 g | `discountedSellingPrice / weightInGms`, sorted lowest first |
| Q7 | Weight band for each product | Low under 1,000 g, Medium under 5,000 g, Bulk otherwise |
| Q8 | Total inventory weight by category | Sum of `weightInGms × availableQuantity` |

All prices in these queries are in rupees, because the cleaning step has already run.

## Cleaning notes and pitfalls

- **The paise-to-rupees update is not idempotent.** Running it twice divides prices by 100 twice. If you need to run it again, drop the table, recreate it, reload the CSV, and then run section 3 once.
- **Order matters.** The delete in section 3 runs before the conversion, so the `mrp = 0` check compares against the raw value.
- **Products with zero selling price are kept.** The delete only removes zero-MRP rows. If a product has a zero selling price but a non-zero MRP, it stays in the table, and it will affect Q3, Q6 and the averages.
- **Duplicate names are not duplicate SKUs.** The duplicate check groups by `name`. Different products can share a name, such as the same item in different sizes, so review the output before treating these as duplicates.
- **Column names are case-sensitive in your SQL.** PostgreSQL folds unquoted identifiers to lowercase, so `discountPercent` is stored as `discountpercent`. The queries work because they use the same unquoted names throughout.

## Known limitations

- **Revenue is an estimate.** Q3 multiplies the selling price by the quantity available. It does not reflect actual sales, and it assumes all stock sells at the listed price.
- **Price per gram ignores pack counts.** Q6 uses the listed weight, so multipacks and per-unit weights may not be comparable.
- **Weight bands use fixed cut-offs.** Q7 uses 1 kg and 5 kg. Change the `CASE` values if you need different bands.
- **Results are not checked against a reference.** The queries have been reviewed for logic, but the results have not been compared with a known-good output.

