# 📊 Sales & Customer Data Analytics SQL Project

A comprehensive MySQL exploratory data analysis (EDA) and reporting project built on a star-schema sales warehouse (`baraa.fact_sales`, `baraa.dim_customers`, and `baraa.dim_products`). This repository contains analytical queries covering time-series trends, cumulative running totals, year-over-year product performance, category revenue contributions, customer/product segmentation, and reusable reporting views.

---

## 🗂️ Database Schema

![Database Schema EER Diagram](documentation/model.jpg)

- **`baraa.fact_sales`** — Transactional order records (`order_number`, `product_key`, `customer_key`, `order_date`, `shipping_date`, `due_date`, `sales_amount`, `quantity`, `price`).
- **`baraa.dim_customers`** — Customer demographic attributes (`customer_key`, `customer_id`, `customer_number`, `first_name`, `last_name`, `country`, `marital_status`, `gender`, `birthdate`, `create_date`).
- **`baraa.dim_products`** — Product catalog and pricing details (`product_key`, `product_id`, `product_number`, `product_name`, `category_id`, `category`, `subcategory`, `maintenance`, `cost`, `product_line`, `start_date`).

---

## 🔍 Analytical SQL Queries

### 1. Sales, Quantity & Customers by Year and Month
Tracks monthly business volume, active customer counts, and revenue over time.

~~~sql
-- Write a Query to find total_customers, total_quantity, total_sales by Year & month
SELECT
    YEAR(order_date) AS Years,
    MONTH(order_date) AS Month_Num,
    MONTHNAME(order_date) AS Months,
    COUNT(DISTINCT customer_key) AS total_customers,
    SUM(quantity) AS total_quantity,
    SUM(sales_amount) AS total_sales
FROM baraa.fact_sales
WHERE order_date IS NOT NULL
GROUP BY Years, Month_Num, Months
ORDER BY Years ASC, Month_Num ASC;
~~~

---

### 2. Monthly Sales & Cumulative Running Total
Calculates monthly sales alongside a window-function running total across months.

~~~sql
-- Calculate the total sales per month and the running total of sales over time
SELECT
    MONTH(order_date) AS Month_Num,
    MONTHNAME(order_date) AS Months,
    SUM(sales_amount) AS total_sales,
    SUM(SUM(sales_amount)) OVER (
        ORDER BY MONTH(order_date)
    ) AS running_sales
FROM baraa.fact_sales
WHERE order_date IS NOT NULL
GROUP BY
    MONTH(order_date),
    MONTHNAME(order_date)
ORDER BY
    MONTH(order_date);
~~~

---

### 3. Yearly Product Performance (YoY & Average Comparison)
Compares each product's annual sales against both its historical average and its prior year's sales using CTEs and `LAG()`.

~~~sql
-- Analyze the yearly performance of products by comparing each product's sales
-- to both its average sales performance and the previous year's sales.
WITH my_cte AS (
    SELECT
        YEAR(s.order_date) AS Years,
        p.product_name,
        SUM(s.sales_amount) AS current_sales,
        ROUND(AVG(s.sales_amount), 0) AS avg_sales
    FROM baraa.fact_sales s
    LEFT JOIN baraa.dim_products p
        ON s.product_key = p.product_key
    WHERE s.order_date IS NOT NULL
    GROUP BY
        YEAR(s.order_date),
        p.product_name
),
with_prev AS (
    SELECT
        Years,
        product_name,
        current_sales,
        LAG(current_sales) OVER (
            PARTITION BY product_name
            ORDER BY Years ASC
        ) AS prev_year_sales,
        avg_sales
    FROM my_cte
)
SELECT
    Years,
    product_name,
    current_sales,
    prev_year_sales,
    current_sales - prev_year_sales AS diff_from_prev,
    avg_sales,
    current_sales - avg_sales AS diff_from_avg,
    CASE
        WHEN current_sales > avg_sales THEN 'Above Average'
        WHEN current_sales < avg_sales THEN 'Below Average'
        ELSE 'Equal Average'
    END AS avg_status
FROM with_prev
ORDER BY
    product_name,
    Years;
~~~

---

### 4. Part-to-Whole Analysis: Category Contribution to Overall Sales
Determines which product categories drive the largest percentage share of total revenue.

~~~sql
-- Which categories contribute the most to overall sales
WITH my_cte AS (
    SELECT
        p.category,
        SUM(s.sales_amount) AS total_sales
    FROM baraa.fact_sales s
    LEFT JOIN baraa.dim_products p
        ON s.product_key = p.product_key
    WHERE s.order_date IS NOT NULL
    GROUP BY p.category
)
SELECT
    category,
    total_sales,
    SUM(total_sales) OVER () AS overall_sales,
    CONCAT(ROUND(total_sales * 100.0 / NULLIF(SUM(total_sales) OVER (), 0), 2), '%') AS pct_of_overall_sales
FROM my_cte
ORDER BY total_sales DESC;
~~~

---

### 5. Product Cost Range Segmentation
Buckets products into cost tiers and counts how many products fall into each range.

~~~sql
-- Segment products into cost ranges and count how many products fall into each segment
WITH my_cte AS (
    SELECT
        product_name,
        cost,
        CASE
            WHEN cost < 100 THEN 'Below 100'
            WHEN cost BETWEEN 100 AND 500 THEN '100-500'
            WHEN cost BETWEEN 500 AND 1000 THEN '500-1000'
            ELSE 'Above 1000'
        END AS segmentation
    FROM baraa.dim_products
    WHERE product_name IS NOT NULL
      AND cost IS NOT NULL
)
SELECT
    segmentation,
    COUNT(product_name) AS total_products
FROM my_cte
GROUP BY segmentation
ORDER BY segmentation;
~~~

---

### 6. Customer Spending Behavior Segmentation
Classifies customers into **VIP**, **Regular**, and **New** segments based on purchase lifespan and total spend.

~~~sql
-- Group customers into three segments based on their spending behavior:
-- VIP: at least 12 months of history and spending more than €5,000.
-- Regular: at least 12 months of history but spending €5,000 or less.
-- New: lifespan less than 12 months.
WITH customer_spending AS (
    SELECT
        c.customer_key,
        CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
        SUM(s.sales_amount) AS total_sales,
        MIN(s.order_date) AS first_order,
        MAX(s.order_date) AS last_order,
        TIMESTAMPDIFF(MONTH, MIN(s.order_date), MAX(s.order_date)) AS lifespan_months
    FROM baraa.fact_sales s
    LEFT JOIN baraa.dim_customers c
        ON s.customer_key = c.customer_key
    WHERE s.order_date IS NOT NULL
      AND s.sales_amount IS NOT NULL
    GROUP BY
        c.customer_key,
        c.first_name,
        c.last_name
),
segmented_customers AS (
    SELECT
        customer_key,
        customer_name,
        total_sales,
        lifespan_months,
        CASE
            WHEN lifespan_months >= 12 AND total_sales > 5000 THEN 'VIP'
            WHEN lifespan_months >= 12 AND total_sales <= 5000 THEN 'Regular'
            ELSE 'New'
        END AS customer_segment
    FROM customer_spending
)
SELECT
    customer_segment,
    COUNT(customer_key) AS total_customers,
    SUM(total_sales) AS total_sales
FROM segmented_customers
GROUP BY customer_segment
ORDER BY total_customers DESC;
~~~

---

## 📈 Reporting Views

### 7. Customer Report View (`baraa.report_customers`)
Consolidates customer demographics, age groups, spending tiers, order metrics, recency, average order value (AOV), and average monthly spend into a reusable view.

~~~sql
-- 1. Gathers essential fields such as names, ages, and transaction details.
-- 2. Segments customers into categories (VIP, Regular, New) and age groups.
-- 3. Aggregates customer-level metrics: total orders, total sales, total quantity purchased, total products, lifespan (in months).
-- 4. Calculates valuable KPIs: recency (months since last order), average order value, average monthly spend.
CREATE OR REPLACE VIEW baraa.report_customers AS
WITH base_query AS (
    SELECT
        f.order_number,
        f.product_key,
        f.order_date,
        f.sales_amount,
        f.quantity,
        c.customer_key,
        c.customer_number,
        CONCAT(c.first_name, ' ', c.last_name) AS full_name,
        TIMESTAMPDIFF(YEAR, c.birthdate, CURDATE()) AS age_years
    FROM baraa.fact_sales f
    LEFT JOIN baraa.dim_customers c
        ON f.customer_key = c.customer_key
    WHERE f.order_date IS NOT NULL
),
customer_aggregation AS (
    SELECT
        customer_key,
        customer_number,
        full_name AS customer_name,
        age_years AS age,
        COUNT(DISTINCT order_number) AS total_orders,
        SUM(sales_amount) AS total_sales,
        SUM(quantity) AS total_quantity,
        COUNT(DISTINCT product_key) AS total_products,
        MIN(order_date) AS first_order_date,
        MAX(order_date) AS last_order_date,
        TIMESTAMPDIFF(MONTH, MIN(order_date), MAX(order_date)) AS lifespan
    FROM base_query
    GROUP BY
        customer_key,
        customer_number,
        full_name,
        age_years
),
segmentation AS (
    SELECT
        customer_key,
        customer_number,
        customer_name,
        age,
        CASE
            WHEN age IS NULL THEN 'Unknown'
            WHEN age < 20 THEN 'Under 20'
            WHEN age BETWEEN 20 AND 29 THEN '20-29'
            WHEN age BETWEEN 30 AND 39 THEN '30-39'
            WHEN age BETWEEN 40 AND 49 THEN '40-49'
            ELSE '50 and above'
        END AS age_group,
        CASE
            WHEN lifespan >= 12 AND total_sales > 5000 THEN 'VIP'
            WHEN lifespan >= 12 AND total_sales <= 5000 THEN 'Regular'
            ELSE 'New'
        END AS customer_segment,
        last_order_date,
        TIMESTAMPDIFF(MONTH, last_order_date, CURDATE()) AS recency,
        total_orders,
        total_quantity,
        total_sales,
        total_products,
        lifespan,
        CASE
            WHEN total_orders = 0 OR total_sales = 0 THEN 0
            ELSE ROUND(total_sales / total_orders, 2)
        END AS avg_order_value,
        CASE
            WHEN lifespan = 0 THEN total_sales
            ELSE ROUND(total_sales / lifespan, 2)
        END AS avg_monthly_spend
    FROM customer_aggregation
)
SELECT *
FROM segmentation;
~~~

---

### 8. Product Report View (`baraa.report_products`)
Consolidates product attributes, performance tiers, sales metrics, unique customer reach, recency, average order revenue (AOR), and average monthly revenue into a reusable view.

~~~sql
-- 1. Gathers essential fields such as product name, category, subcategory, and cost.
-- 2. Segments products by revenue to identify High-Performers, Mid-Range, or Low-Performers.
-- 3. Aggregates product-level metrics: total orders, total sales, total quantity sold, total customers (unique), lifespan (in months).
-- 4. Calculates valuable KPIs: recency (months since last sale), average order revenue (AOR), average monthly revenue.
CREATE OR REPLACE VIEW baraa.report_products AS
WITH base_query AS (
    SELECT
        f.order_number,
        f.product_key,
        f.customer_key,
        f.order_date,
        f.sales_amount,
        f.quantity,
        p.product_id,
        p.product_name,
        p.category,
        p.subcategory,
        p.cost
    FROM baraa.fact_sales f
    LEFT JOIN baraa.dim_products p
        ON f.product_key = p.product_key
    WHERE f.order_date IS NOT NULL
),
product_aggregation AS (
    SELECT
        product_key,
        product_id,
        product_name,
        category,
        subcategory,
        cost,
        COUNT(DISTINCT order_number) AS total_orders,
        SUM(sales_amount) AS total_sales,
        SUM(quantity) AS total_quantity_sold,
        COUNT(DISTINCT customer_key) AS total_customers,
        MIN(order_date) AS first_order_date,
        MAX(order_date) AS last_order_date,
        TIMESTAMPDIFF(MONTH, MIN(order_date), MAX(order_date)) AS lifespan
    FROM base_query
    GROUP BY
        product_key,
        product_id,
        product_name,
        category,
        subcategory,
        cost
)
SELECT
    product_key,
    product_id,
    product_name,
    category,
    subcategory,
    cost,
    CASE
        WHEN lifespan >= 12 AND total_sales > 5000 THEN 'High Performer'
        WHEN lifespan >= 12 AND total_sales <= 5000 THEN 'Mid Performer'
        ELSE 'Low Performer'
    END AS product_segment,
    last_order_date,
    TIMESTAMPDIFF(MONTH, last_order_date, CURDATE()) AS recency,
    total_orders,
    total_sales,
    total_quantity_sold,
    total_customers,
    lifespan,
    CASE
        WHEN total_orders = 0 OR total_sales = 0 THEN 0
        ELSE ROUND(total_sales / total_orders, 2)
    END AS avg_order_revenue,
    CASE
        WHEN lifespan = 0 THEN total_sales
        ELSE ROUND(total_sales / lifespan, 2)
    END AS avg_monthly_revenue
FROM product_aggregation;
~~~
