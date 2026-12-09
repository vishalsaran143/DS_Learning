# Sales Performance Analysis (SQL + Power BI)
 
**Dataset:** 20,000 e-commerce orders, Jan 2023 - Dec 2025 (revenue 222.08M, profit 34.34M, overall margin 15.46%).
**Tools:** MySQL (analysis), Power BI (3-page dashboard).
**Note:** Built with AI assistance for query planning and analysis structure. I ran every query myself and verified the results (for example, category totals reconciled against the sum of their products).
 
**Core question:** Where does profit come from, and where does it leak?
 
---
 
## Key findings
 
1. **Profit is concentrated in two products.** Laptop generates 58.6% of total profit; Laptop + Smartphone together generate about 75%.
2. **Heavy discounts erode margin.** Margin falls from 17.4% (no discount) to 15.1% (1-10%), 11.7% (11-20%) and 4.1% (21-30%).
3. **Loss-making orders appear only above 10% discount.** Of 20,000 orders, 387 (1.9%) lose money. None occur at 0-10% discount; 3.8% of orders at 11-20% and 32.9% of orders at 21-30% are loss-making. Total loss is small (about 138k, roughly 0.4% of profit).
4. **Revenue grew about 25% in 2025** (about 69.4M in 2024 to about 86.5M in 2025). Revenue spikes every Oct-Nov (about 9-10M per month vs 4-6M otherwise).
5. **East region is weaker because of customer count and repeat orders, not order value.** East customers place about 1.48 orders each vs about 1.98 in South.
 
## Recommendations
 
- **Review or cap discounts above 20%.** Estimated upside is at most about 1.7% of total profit (an upper bound that assumes customers would still buy at a lower discount). Run a pilot first.
- **Test retention efforts in the East region.**
- **Reduce dependence on two products** (risk point, not a profit lever).
 
## Limitations (important)
 
- The data looks synthetic: margins, discounts and ratings are almost uniform across categories, regions and months.
- Discount appears random, so this analysis **cannot measure whether discounts increase order volume**. It only shows the margin cost.
- The Oct-Nov spike is observed, but its cause is not in the data.
- Currency is not stated in the data.
- Differences in margin between categories (15.4-16.3%), channels and regions are small and should not drive conclusions on their own.
 
## Dashboard (Power BI)
 
| Page | Contents |
|---|---|
| 1. Overview | Revenue, profit and margin cards; monthly revenue trend; revenue by category |
| 2. Profit concentration | Profit by product (bar chart) and profit share table |
| 3. Discount impact | Margin and loss-order rate by discount bucket, summary table |
 
**DAX measures used:**
 
```
Total Revenue = SUM(sales_data[sales])
Total Profit  = SUM(sales_data[profit])
Margin %      = DIVIDE([Total Profit], [Total Revenue])
Orders        = COUNTROWS(sales_data)
Loss Orders   = CALCULATE(COUNTROWS(sales_data), sales_data[profit] < 0) + 0
Loss Order %  = DIVIDE([Loss Orders], [Orders])
Profit % of Total = DIVIDE([Total Profit], CALCULATE([Total Profit], ALLSELECTED(sales_data)))
```
 
`discount_bucket` is a Power Query custom column:
 
```
if [discount] = 0 then "0%" else if [discount] <= 0.10 then "1-10%" else if [discount] <= 0.20 then "11-20%" else "21-30%"
```
 
## Data validation done
 
- Discount range confirmed as 0.00 - 0.30.
- Electronics category total (about 186.9M) reconciled with the sum of its five products.
- Power BI card totals (222.08M sales, 34.34M profit) match the SQL totals.
 
---
 
## SQL queries
 
All queries are for MySQL 8+ on the table `Sale_data`.
 
### 1. Data quality
 
**Q: Are there NULLs, duplicate orders, or rows where sales does not match `unit_price * quantity * (1 - discount)`?** (all values should be 0)
 
```sql
SELECT
  SUM(sales IS NULL)      AS null_sales,
  SUM(profit IS NULL)     AS null_profit,
  SUM(discount IS NULL)   AS null_discount,
  SUM(order_date IS NULL) AS null_date,
  COUNT(*) - COUNT(DISTINCT order_id) AS duplicate_orders,
  SUM(ABS(sales - unit_price * quantity * (1 - discount)) > 1) AS formula_mismatch
FROM Sale_data;
```
 
**Q: What is the discount range?** (observed: 0.00 to 0.30)
 
```sql
SELECT MIN(discount), MAX(discount) FROM Sale_data;
```
 
### 2. Where does the money come from?
 
**Q: How does each category perform?**
 
```sql
SELECT
  category,
  COUNT(*)                          AS total_orders,
  SUM(quantity)                     AS total_units,
  ROUND(SUM(sales), 2)              AS total_sales,
  ROUND(SUM(profit), 2)             AS total_profit,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct,
  ROUND(AVG(sales), 2)              AS avg_order_value,
  ROUND(AVG(rating), 2)             AS avg_rating
FROM Sale_data
GROUP BY category
ORDER BY total_sales DESC;
```
 
**Q: Which are the top 10 products by revenue?**
 
```sql
SELECT
  product,
  category,
  SUM(quantity)           AS total_units,
  ROUND(SUM(sales), 2)    AS total_revenue,
  ROUND(SUM(profit), 2)   AS total_profit
FROM Sale_data
GROUP BY product, category
ORDER BY total_revenue DESC
LIMIT 10;
```
 
**Q: Does the category total equal the sum of its products?** (reconciliation; Electronics should be about 186.9M)
 
```sql
SELECT product, ROUND(SUM(sales), 2) AS total_sales
FROM Sale_data
WHERE category = 'Electronics'
GROUP BY product
ORDER BY total_sales DESC;
```
 
**Q: How concentrated is profit?** (Pareto)
 
```sql
SELECT
  product,
  ROUND(SUM(profit), 2) AS total_profit,
  ROUND(100 * SUM(profit) / SUM(SUM(profit)) OVER (), 2) AS pct_of_total,
  ROUND(100 * SUM(SUM(profit)) OVER (ORDER BY SUM(profit) DESC)
        / SUM(SUM(profit)) OVER (), 2) AS cumulative_pct
FROM Sale_data
GROUP BY product
ORDER BY total_profit DESC;
```
 
### 3. Region, channel, time
 
**Q: How do regions compare, and how often do customers come back?**
 
```sql
SELECT
  region,
  COUNT(DISTINCT customer_id) AS customers,
  COUNT(*)                    AS orders,
  ROUND(COUNT(*) / COUNT(DISTINCT customer_id), 2) AS orders_per_customer,
  ROUND(SUM(sales), 2)        AS revenue,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct
FROM Sale_data
GROUP BY region
ORDER BY revenue DESC;
```
 
**Q: Which channel brings the most revenue?**
 
```sql
SELECT
  channel,
  COUNT(*)             AS orders,
  ROUND(SUM(sales), 2) AS revenue,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct
FROM Sale_data
GROUP BY channel
ORDER BY revenue DESC;
```
 
**Q: How did revenue change year over year?**
 
```sql
SELECT
  YEAR(order_date)     AS yr,
  ROUND(SUM(sales), 2) AS revenue,
  COUNT(*)             AS orders
FROM Sale_data
GROUP BY YEAR(order_date)
ORDER BY yr;
```
 
**Q: What does the monthly trend look like?**
 
```sql
SELECT
  YEAR(order_date)  AS yr,
  MONTH(order_date) AS mth,
  ROUND(SUM(sales), 2) AS revenue,
  COUNT(*)             AS orders,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct
FROM Sale_data
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY yr, mth;
```
 
### 4. Where does the money leak?
 
**Q: How does margin change with discount level?**
 
```sql
SELECT
  CASE
    WHEN discount = 0     THEN '0 No Discount'
    WHEN discount <= 0.10 THEN '1 (1-10%)'
    WHEN discount <= 0.20 THEN '2 (11-20%)'
    ELSE                       '3 (21-30%)'
  END AS discount_bucket,
  COUNT(*)              AS orders,
  ROUND(SUM(sales), 2)  AS revenue,
  ROUND(SUM(profit), 2) AS profit,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct,
  ROUND(AVG(profit), 2) AS avg_profit_per_order
FROM Sale_data
GROUP BY discount_bucket
ORDER BY discount_bucket;
```
 
**Q: Is heavy discounting concentrated in certain categories?** (observed: no, about 0.06 average discount everywhere)
 
```sql
SELECT
  category,
  ROUND(AVG(discount), 3) AS avg_discount,
  ROUND(100 * SUM(discount > 0.10) / COUNT(*), 1) AS pct_orders_above_10
FROM Sale_data
GROUP BY category;
```
 
**Q: Is discounting heavier in the Oct-Nov peak months?** (observed: no)
 
```sql
SELECT
  YEAR(order_date)  AS yr,
  MONTH(order_date) AS mth,
  ROUND(AVG(discount), 3) AS avg_discount,
  ROUND(100 * SUM(discount > 0.10) / COUNT(*), 1) AS pct_above_10
FROM Sale_data
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY yr, mth;
```
 
**Q: How many orders lose money?** (observed: 387 of 20,000)
 
```sql
SELECT COUNT(*) AS loss_orders FROM Sale_data WHERE profit < 0;
```
 
**Q: At which discount level do loss-making orders occur?**
 
```sql
SELECT
  CASE
    WHEN discount = 0     THEN '0'
    WHEN discount <= 0.10 THEN '1-10'
    WHEN discount <= 0.20 THEN '11-20'
    ELSE                       '21-30'
  END AS bucket,
  COUNT(*)              AS loss_orders,
  ROUND(SUM(profit), 2) AS total_loss
FROM Sale_data
WHERE profit < 0
GROUP BY bucket;
```
 
**Q: Which products account for the losses?**
 
```sql
SELECT
  product,
  COUNT(*)              AS loss_orders,
  ROUND(SUM(profit), 2) AS total_loss
FROM Sale_data
WHERE profit < 0
GROUP BY product
ORDER BY total_loss ASC
LIMIT 10;
```
 
**Q: Is the discount effect specific to Laptops, or the same everywhere?** (observed: same pattern as the whole business)
 
```sql
SELECT
  CASE
    WHEN discount = 0     THEN '0'
    WHEN discount <= 0.10 THEN '1-10'
    WHEN discount <= 0.20 THEN '11-20'
    ELSE                       '21-30'
  END AS bucket,
  COUNT(*)              AS orders,
  ROUND(SUM(sales), 2)  AS revenue,
  ROUND(SUM(profit), 2) AS profit,
  ROUND(100 * SUM(profit) / SUM(sales), 2) AS margin_pct,
  ROUND(100 * SUM(profit < 0) / COUNT(*), 1) AS pct_loss_orders
FROM Sale_data
WHERE product = 'Laptop'
GROUP BY bucket
ORDER BY bucket;
```
 
---
 
## Files
 
- `README.md` - this document
- `queries.sql` - all SQL queries
- `Sales_Analysis.pbix` - Power BI dashboard
- `dashboard.pdf` - exported dashboard pages
 
