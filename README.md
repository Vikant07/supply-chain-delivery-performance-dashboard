# Supply Chain Delivery Performance Dashboard
### Olist E-commerce Fulfilment & Delivery Performance Analysis

**Portfolio project | Python / pandas · SQL / SQLite · Power BI**

This project analyses the Olist Brazilian E-Commerce Public Dataset to understand delivery reliability, fulfilment duration, customer review patterns, freight economics, customer geography and seller concentration.

## Business problem

**What factors are associated with late delivery, freight cost variation and customer review scores in an e-commerce fulfilment operation?**

The analysis quantifies delivery outcomes, compares customer feedback by delivery cohort, identifies geographic differences, and examines freight and seller concentration. It is descriptive: observed associations are not presented as proof of causation.

## Validated headline results

| Metric | Result | Definition |
|---|---:|---|
| Unique orders | **99,441** | Distinct order_id |
| Delivered orders | **96,478** | order_status = delivered |
| Eligible delivered orders | **96,470** | Valid purchase, actual-delivery and estimated-delivery timestamps |
| Late delivered orders | **7,826** | Actual delivery date after estimated date |
| Late delivery rate | **8.11%** | 7,826 / 96,470 eligible orders |
| On time / early | **88,644 (91.89%)** | Actual delivery on or before estimate |
| Average delivery duration | **12.56 days** | Purchase to actual customer delivery |
| Average delay vs estimate | **-11.18 days** | Negative = earlier than estimate on average |
| Review score by outcome | **4.29 vs 2.57** | Order-level means: on-time/early vs late |
| Total freight | **2.252M** | All 112,650 order-item rows, dataset currency units |
| Average freight per item | **19.99** | Order-item grain |
| Freight / item sales | **16.57%** | Sum freight / sum item sales |

The late-versus-on-time review gap is an association, not a causal estimate. Freight values are shown without a currency symbol because the supplied project evidence does not establish a currency convention for external comparison.

## Dataset and table grain

The analysis uses nine cleaned relational tables:

| Table | Rows | Natural grain |
|---|---:|---|
| orders_clean | 99,441 | One row per order |
| customers_clean | 99,441 | One row per customer record |
| order_items_clean | 112,650 | One row per order item |
| payments_clean | 103,886 | One row per payment sequence |
| reviews_clean | 99,224 | Review record |
| products_clean | 32,951 | One row per product |
| sellers_clean | 3,095 | One row per seller |
| geolocation_clean | 19,015 | One row per ZIP-prefix lookup |
| category_translation_clean | 71 | One row per category mapping |

Orders, items, payments and reviews have different grains. One-to-many tables must be aggregated before order-level joins to avoid multiplying order records. Category and seller analyses remain at order-item grain.

## Methodology

1. Profile table sizes, types, missing values, duplicates, candidate keys and tested relationships.
2. Convert order timestamps and derive delivery duration, delay and late-delivery classification.
3. Aggregate items, payments and reviews to order grain before combining with orders.
4. Analyse service, customer reviews, regional patterns, freight categories and seller geography.
5. Reconcile KPI definitions and use Power BI to communicate the results.

**Technology:** Python, pandas, NumPy, Matplotlib, SQLite SQL, Power BI and Jupyter Notebook.

## Key findings

- 8.11% of eligible delivered orders were late; 91.89% arrived on or before the estimated date.
- Late orders averaged **2.57 / 5** in order-level review score versus **4.29 / 5** for on-time/early orders.
- Rio de Janeiro had a 13.47% late rate across 12,350 eligible orders; Bahia had 14.04% across 3,256. These are useful diagnostic priorities because rate and volume overlap.
- São Paulo represented 71.32% of seller-side order-item volume (80,342 items across 1,849 sellers).
- Freight represented 16.57% of recorded item sales at full item-table grain.

## Power BI dashboard

The four dashboard images are stored in powerbi/:

1. [Executive Overview](powerbi/overview.png)
2. [Delivery & Logistics Performance](powerbi/page%202.png)
3. [Product, Freight & Seller Performance](powerbi/page%203.png)
4. [Data Quality & Model Overview](powerbi/page%204.png)

The latest Page 4 screenshot now shows table-wise source row counts and the Executive Overview shows 99K unique orders. However, small table labels round to 0.00M and should use Display units = None. The missing-value chart shows 0 for each table because the current calculation checks only a selected key column, not all columns; rename it to a primary-key missing check or rebuild it as a full null-cell audit. The category chart shows 71 mapped / 3 unmapped distinct categories (95.95%), which is a different denominator from the reviewed report's 98.11% product-row translation coverage. The review KPI's 99.33% also differs from 99.23% across all orders; label its denominator. Chart 5's 100% bars appear to show primary-key completeness, not FK referential integrity. The governance matrix contains eight entries including Calendar and omits geolocation_clean and category_translation_clean. The monthly late-rate spike still needs denominator and filter-context validation.

## Important verification note

The Jupyter notebook currently stored under notebooks/ecommerce-order-supply-chain-dataset.ipynb identifies a separate Kaggle source (bytadit/ecommerce-order-dataset) and loads five source files (Customers, Orders, OrderItems, Payments and Products). It is **not** the nine-table Olist analysis notebook and should not be described as the execution evidence for the Olist figures. The uploaded notebook was code-reviewed only; it has no saved outputs and its Kaggle raw inputs were not supplied in the review. The Olist headline figures above are drawn from the reviewed analysis and its documented cleaned-table / SQLite reconciliation. The current screenshot-level dashboard values have also been checked for denominator and grain differences; see the Page 4 QA notes above.

The PBIX and its DAX definitions were not part of the review upload, so dashboard screenshots are visual evidence rather than a full PBIX model audit.

## Repository layout

```text
.
├── README.md
├── Reports/
│   ├── README.md
│   ├── Project_Report.md
│   └── Executive_Presentation_Slide_Notes.md
├── data/
├── notebooks/
├── powerbi/
└── sql/
```

## Business use and limitations

The findings support KPI standardisation and prioritised diagnostics. They do not prove carrier fault, route causation, financial loss, guaranteed savings or delivery improvements. Carrier identifiers, dispatch and handover timestamps, route distance, transfer events, delivery exceptions and promised-ETA history are not available in the supplied evidence. The data is historical, not live tracking or a forecast.

## Reports

- [Project report (Markdown)](Reports/Project_Report.md)
- [Executive presentation slide notes](Reports/Executive_Presentation_Slide_Notes.md)
- [Reviewed analysis report (PDF)](Olist_Fulfilment_Delivery_Analysis_Report_Reviewed.pdf)
- [Business problem definition (PDF)](Olist_Ecommerce_Business_Problem.pdf)