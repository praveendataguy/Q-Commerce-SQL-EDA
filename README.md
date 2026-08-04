Q-Commerce Product & Inventory Data Analysis

A PostgreSQL-based data analysis pipeline designed to analyze product, price, and inventory data for a quick-commerce (Zepto) dataset. This repository covers table creation, Exploratory Data Analysis (EDA), data cleaning, and key business insights.

🛠 Tech Stack

Database Management System: PostgreSQL

Domain: Quick-Commerce (Q-Commerce) Logistics & Inventory

📁 Repository Structure & Workflow

1. Schema Definition

Creates the primary zepto inventory table with constraints on product identity, pricing metrics, weight, and stock availability.

2. Exploratory Data Analysis (EDA)

Initial data verification queries to evaluate dataset completeness and integrity:

Total record counts and sample data inspection.

Missing/Null value checks across critical attributes.

Unique category breakdown.

Stock distribution analysis (in-stock vs out-of-stock).

Duplicate SKU identification based on product names.

3. Data Cleaning 

Pre-processing queries executed prior to analysis:

Invalid Entry Removal: Purged records where the Maximum Retail Price (mrp) is 0.

Currency Normalization: Converted values in mrp and discountedSellingPrice from paise to rupees ($\text{Price} \div 100$).

4. Business Insights & Analytics

The script answers core operational questions across key metrics:

Top Value Products: Identifies products offering the highest discount percentage.

High-Value Stockouts: Flags items out of stock with an MRP $> 300$.

Category Revenue: Calculates estimated inventory revenue ($\text{Discounted Price} \times \text{Available Quantity}$).

Low-Discount Premium Items: Isolates items with MRP $> 500$ and discount $< 10\%$.

Category Discount Benchmarks: Ranks top 5 categories by average discount percentage.

Unit Economics (Price/Gram): Evaluates cost-per-gram efficiency for items over $100\text{g}$.

Weight Segmentation: Categorizes items into Low ($<1\text{kg}$), Medium ($1\text{kg} - 5\text{kg}$), and Bulk ($\ge 5\text{kg}$) buckets using CASE statements.

Inventory Logistics: Computes total inventory weight burden per category.

🚀 How to Run

Clone this repository to your local setup.

Open your preferred PostgreSQL client (pgAdmin, DBeaver, or psql).

Connect to your database instance and run the script sequentially from Schema Creation to Business Insights.