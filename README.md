# Zepto E-commerce SQL Data Analysis

SQL analysis of a Zepto-style e-commerce inventory dataset. I used it to practice the same workflow a retail or quick-commerce analyst would: load messy catalog data, clean it, then answer pricing, stock, and revenue questions.

## Project Overview

- Set up a PostgreSQL inventory table from CSV
- Exploratory analysis of categories, availability, and duplicate SKUs
- Data cleaning (invalid prices, paise → rupees)
- Business queries on discounts, stockouts, estimated revenue, and inventory weight

## Dataset

Each row is a SKU. The same product name can appear more than once (different pack sizes, weights, discounts, or categories).

| Column | Description |
| --- | --- |
| `sku_id` | Unique identifier for each product entry (synthetic primary key) |
| `name` | Product name as it appears on the app |
| `category` | Category (Fruits, Snacks, Beverages, etc.) |
| `mrp` | Maximum Retail Price (originally in paise, converted to ₹) |
| `discountPercent` | Discount applied on MRP |
| `discountedSellingPrice` | Final price after discount (converted to ₹) |
| `availableQuantity` | Units available in inventory |
| `weightInGms` | Product weight in grams |
| `outOfStock` | Boolean flag for stock availability |
| `quantity` | Units per package (mixed with grams for loose produce) |

## Workflow

### 1. Database & table

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

### 2. Data import

Loaded the CSV in pgAdmin. If import is unavailable:

```sql
\copy zepto(category,name,mrp,discountPercent,availableQuantity,
         discountedSellingPrice,weightInGms,outOfStock,quantity)
FROM 'zepto_v2.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```

UTF-8 encoding issues were resolved by saving the file as CSV UTF-8.

### 3. Data exploration

- Row count and sample rows
- Null checks across columns
- Distinct product categories
- In-stock vs out-of-stock counts
- Product names that map to multiple SKUs

### 4. Data cleaning

- Removed rows where MRP or discounted selling price was zero
- Converted `mrp` and `discountedSellingPrice` from paise to rupees

### 5. Business insights

- Top 10 best-value products by discount percentage
- High-MRP products that are out of stock
- Estimated revenue by category
- Expensive products (MRP > ₹500) with discount under 10%
- Top 5 categories by average discount
- Price per gram for value-for-money products
- Weight buckets: Low, Medium, Bulk
- Total inventory weight per category

## How to run

1. Clone this repository and open `Zepto_SQL_data_analysis.sql`.
2. Create a PostgreSQL database and run the SQL file (table creation, EDA, cleaning, analysis).
3. Import `zepto_v2.csv` (convert to UTF-8 if needed).

The SQL file includes table creation, exploration, cleaning, and the analysis queries.
