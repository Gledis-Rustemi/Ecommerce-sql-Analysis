# E-commerce Sales Analysis with SQL

An SQL analysis of a Brazilian online marketplace, looking at which product categories and regions drive revenue, and how delivery performance relates to customer reviews.

## Question

Which product categories and regions drive the most revenue, and does slow or late delivery lead to worse customer reviews?

## Data

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle
- **Structure:** 9 linked tables covering customers, orders, order items, products, sellers, payments, reviews, geolocation and category name translations
- **Scope of analysis:** delivered orders only; revenue uses item price and excludes shipping costs; values are in Brazilian reais (R$)

The raw data is not included in this repository because of its size. Download it from the Kaggle link above and place the CSV files in a folder called `archive (3)` next to the notebook to rerun the analysis.

## Tools

- **SQLite** (via Python's built-in `sqlite3`) for all analysis queries
- **pandas** to load the CSV files into the database and display query results
- **matplotlib** for charts

## SQL techniques used

- `JOIN`s across up to four tables
- `GROUP BY` with aggregate functions (`COUNT`, `SUM`, `AVG`)
- Common table expressions (`WITH`)
- `CASE WHEN` for banding and conditional counts
- Date arithmetic with `julianday()` and `date()`
- Window functions (`SUM() OVER ()`) for revenue share and running totals

## Key findings

### 1. Late deliveries are linked to much worse reviews

![Delivery time and reviews](chart_delivery_reviews.png)

- Average review score falls as delivery takes longer, from 4.42 stars (0-7 days) to 3.12 stars (22+ days).
- Orders delivered after their estimated date average 2.27 stars, against 4.29 for orders on time or early.
- 53.7% of late orders receive a 1-star review, compared with 6.6% of on-time orders, roughly eight times higher.
- Only about 7% of reviewed orders were late, but they account for a disproportionate share of bad reviews.

Missing the promised date appears to matter more than raw delivery speed: late orders score lower than even the slowest delivery band. This suggests setting realistic delivery estimates could be as important as delivering faster. This is an association, not proof of cause.

### 2. Revenue is highly concentrated geographically

![Revenue by state](chart_state_revenue.png)

- São Paulo (SP) generates 38.3% of revenue on its own.
- The top 3 states (SP, RJ, MG) account for 63.4% of revenue, and the top 5 for 73.9%.
- SP has the most orders but the lowest average order value in the top 10 (R$125 against up to R$152 in Bahia), suggesting customers there place more frequent, smaller orders.

### 3. Volume and value come from different categories

![Top categories](chart_categories.png)

- Health & beauty leads on revenue (about R$1.23m).
- Watches & gifts is close behind from far fewer orders, with the highest revenue per order in the top 10 (about R$212).
- Bed, bath & table has the most orders (9,272) but ranks third on revenue, at about R$110 per order.

Revenue per order is calculated per order containing that category, so orders with items from several categories count towards each.

## Limitations

- Revenue excludes shipping costs (`freight_value`).
- The analysis covers delivered orders only.
- Links between delivery and reviews are correlations; late orders may differ in other ways, such as region or product type.
- Some orders have more than one review, which can slightly affect averages.

## Next steps

- Control for region and category when comparing late and on-time reviews.
- Compare shipping costs by state to test the order-value explanation.
- Track monthly revenue trends with window functions such as `LAG()`.

## Files

- `ecommerce_sql_analysis.ipynb`: database setup, SQL queries and charts
- `chart_delivery_reviews.png`, `chart_state_revenue.png`, `chart_categories.png`: chart images
