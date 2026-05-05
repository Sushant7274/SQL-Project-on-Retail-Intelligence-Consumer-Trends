# 📊 Retail Intelligence & Consumer Trends (SQL Project)

## 👤 Author

**Sushant Bhusal**

---

## 🚀 Overview

Performed end-to-end retail data analysis using SQL to extract actionable insights on customer behavior, product performance, and revenue trends for a company **Atliq Technologies.**

This project simulates real-world business scenarios and demonstrates how SQL can be used to answer critical analytical questions.

---

## 🛠️ Tech Stack

* SQL (Joins, CTEs, Window Functions, Aggregations)
* Relational Databases

---

## 📂 Business Questions & SQL Solutions

### 1️⃣ Market Presence in APAC

**Q:** Provide the list of markets where *Atliq Exclusive* operates in the APAC region.

```sql
SELECT DISTINCT market
FROM dim_customer
WHERE customer = 'Atliq Exclusive'
AND region = 'APAC';
```

---

### 2️⃣ Unique Product Growth (2021 vs 2020)

**Q:** What is the percentage increase in unique products in 2021 vs 2020?

```sql
WITH cte1 AS (
    SELECT COUNT(DISTINCT product_code) AS unique_products_2020
    FROM fact_sales_monthly
    WHERE fiscal_year = 2020
   ),
   cte2 AS (
    SELECT COUNT(DISTINCT product_code) AS unique_products_2021
    FROM fact_sales_monthly
    WHERE fiscal_year = 2021
   )
   SELECT
    unique_products_2020,
    unique_products_2021,
    ROUND((unique_products_2021 - unique_products_2020) / unique_products_2020 *    100, 2) AS percentage_chg
FROM cte1
CROSS JOIN cte2;
```

---

### 3️⃣ Product Count by Segment

**Q:** Provide unique product counts for each segment (descending order).

```sql
SELECT segment, COUNT(DISTINCT product_code) AS product_count
FROM dim_product
GROUP BY segment
ORDER BY product_count DESC;
```

---

### 4️⃣ Segment with Highest Growth

**Q:** Which segment had the highest increase in unique products (2021 vs 2020)?

```sql
WITH cte1 AS (
    SELECT
        p.segment,
        COUNT(DISTINCT p.product_code) AS product_count_2020
    FROM dim_product p
    JOIN fact_sales_monthly s ON p.product_code = s.product_code
    WHERE s.fiscal_year = 2020
    GROUP BY p.segment
),
cte2 AS (
    SELECT
        p.segment,
        COUNT(DISTINCT p.product_code) AS product_count_2021
    FROM dim_product p
    JOIN fact_sales_monthly s ON p.product_code = s.product_code
    WHERE s.fiscal_year = 2021
    GROUP BY p.segment
)
SELECT
    cte1.segment,
    product_count_2020,
    product_count_2021,
    (product_count_2021 - product_count_2020) AS difference
FROM cte1
JOIN cte2 ON cte1.segment = cte2.segment
ORDER BY difference DESC
LIMIT 1;
```

---

### 5️⃣ Manufacturing Cost Extremes

**Q:** Get products with highest and lowest manufacturing costs.

```sql
SELECT
p.product_code, 
p.product,
m.manufacturing_cost
FROM dim_product p
JOIN fact_manufacturing_cost m on p.product_code = m.product_code
WHERE
m.manufacturing_cost = (SELECT MAX(manufacturing_cost) FROM fact_manufacturing_cost) OR 
m.manufacturing_cost = (SELECT MIN(manufacturing_cost) FROM fact_manufacturing_cost);
```

---

### 6️⃣ Top Customers by Discount (India, 2021)

**Q:** Top 5 customers receiving highest average pre-invoice discount.

```sql
SELECT
    f.customer_code,
    c.customer,
    ROUND(AVG(f.pre_invoice_discount_pct) * 100, 2) AS average_discount_percentage
FROM fact_pre_invoice_deductions f
JOIN dim_customer c 
ON f.customer_code = c.customer_code
WHERE f.fiscal_year = 2021 AND c.market = 'India'
GROUP BY f.customer_code, c.customer
ORDER BY average_discount_percentage DESC
LIMIT 5;
```

---

### 7️⃣ Monthly Gross Sales (Atliq Exclusive)

**Q:** Monthly gross sales for Atliq Exclusive.

```sql
SELECT
    MONTHNAME(s.date) AS month,
    YEAR(s.date) AS year,
    ROUND(SUM(g.gross_price * s.sold_quantity), 2) AS gross_sales_amount
FROM fact_sales_monthly s
JOIN dim_customer c ON s.customer_code = c.customer_code
JOIN fact_gross_price g ON s.product_code = g.product_code 
AND s.fiscal_year = g.fiscal_year
WHERE c.customer = 'Atliq Exclusive'
GROUP BY month, year
ORDER BY gross_sales_amount DESC;
```

---

### 8️⃣ Best Quarter in 2020

**Q:** Which quarter had maximum total sold quantity in 2020?

```sql
WITH cte1 AS (
    SELECT
        sold_quantity,
        CASE
            WHEN MONTH(date) IN (9, 10, 11)  THEN 'Q1'
            WHEN MONTH(date) IN (12, 1, 2)   THEN 'Q2'
            WHEN MONTH(date) IN (3, 4, 5)    THEN 'Q3'
            WHEN MONTH(date) IN (6, 7, 8)    THEN 'Q4'
        END AS quarter
    FROM fact_sales_monthly
    WHERE fiscal_year = 2020
)
SELECT
    quarter,
    SUM(sold_quantity) AS total_sold_quantity
FROM cte1
GROUP BY quarter
ORDER BY total_sold_quantity DESC;
```

---

### 9️⃣ Channel Contribution (2021)

**Q:** Which channel contributed most to gross sales in 2021?

```sql
WITH cte1 AS (
    SELECT
        c.channel,
        ROUND(SUM(g.gross_price * s.sold_quantity) / 1000000, 2) AS gross_sales_mil
    FROM fact_sales_monthly s
    JOIN dim_customer c ON s.customer_code = c.customer_code
    JOIN fact_gross_price g ON s.product_code = g.product_code
                           AND s.fiscal_year = g.fiscal_year
    WHERE s.fiscal_year = 2021
    GROUP BY c.channel
)
SELECT
    channel,
    gross_sales_mil,
    ROUND(gross_sales_mil / SUM(gross_sales_mil) OVER() * 100, 2) AS percentage
FROM cte1
ORDER BY percentage DESC;
```

---

### 🔟 Top Products per Division

**Q:** Top 3 products in each division by total sold quantity (2021).

```sql
WITH cte1 as
(
SELECT
p.division, 
p.product_code,
p.product, 
SUM(s.sold_quantity) as total_sold_quantity
FROM fact_sales_monthly s
JOIN dim_product p on s.product_code = p.product_code
WHERE s.fiscal_year = 2021
GROUP BY division, p.product_code, p.product
),
cte2 as 
(
    SELECT
        division,
        product_code,
        product,
        total_sold_quantity,
        RANK() OVER(PARTITION BY division ORDER BY total_sold_quantity DESC) AS rank_order
    FROM cte1
)
SELECT *
FROM cte2
WHERE rank_order <=3;
```

---

## 📈 Key Insights

* Identified **high-performing markets and customers**
* Observed **year-over-year product growth trends**
* Highlighted **top-performing segments and products**
* Analyzed **seasonal sales patterns (monthly & quarterly)**
* Determined **revenue contribution by sales channels**
* Evaluated **discount distribution strategies**

---

## 💡 What This Project Demonstrates

* Strong SQL fundamentals applied to real-world problems
* Ability to convert business questions into analytical queries
* Hands-on experience with data-driven decision making

---
