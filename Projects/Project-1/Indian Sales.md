# Sales Performance Analysis (SQL + Power BI)

**Dataset:** 20,000 e-commerce orders, 2023-2025 (revenue 222M, profit 34.3M).
**Tools:** MySQL (analysis), Power BI (dashboard). Built with AI assistance
for query planning; results verified by reconciling category vs product totals.

**Question:** Where does profit come from, and where does it leak?

## Findings
1. Profit is concentrated: Laptop = 58.6%, Laptop + Smartphone = 75% of profit.
2. Margin falls with discount: 17.4% (none) -> 4.1% (21-30%).
   33% of orders at 21-30% discount are loss-making; overall only 1.9% (387 orders).
3. Revenue grew ~25% in 2025; Oct-Nov spikes every year.
4. East region: fewer customers and fewer repeat orders (1.48 per customer vs South 1.98).

## Recommendations
- Review/cap discounts above 20%. Estimated upside is up to ~1.7% of profit; pilot first.
- Test retention efforts in East.
- Reduce dependence on two products.

## Limitations
Synthetic-looking data: margins and discounts are uniform across categories
and months, so I could not measure whether discounts increase order volume.
The Oct-Nov spike is observed but its cause is not in the data.

## Files
- queries.sql, Sales_Analysis.pbix, dashboard.pdf
