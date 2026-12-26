# Supply Chain Delivery Performance Dashboard
### Olist E-commerce Fulfilment & Delivery Performance Analysis

**End-to-end data analytics project | Python · SQL (SQLite) · Power BI**

This project analyses the Olist Brazilian e-commerce marketplace dataset to understand delivery reliability, fulfilment timelines, customer review patterns, freight values, customer geography and seller distribution.

The work is organised as a reproducible analytical workflow: data preparation and exploratory analysis in Python, business-focused queries in SQLite, and an interactive Power BI dashboard for performance monitoring.

---

## 1. Business Problem

An e-commerce order moves through several fulfilment stages, from purchase and approval to seller preparation, carrier handover and final delivery. Delays, freight charges and customer feedback provide useful signals about where the fulfilment operation may need closer investigation.

**Main business question**

> How does delivery performance vary across customer regions and product categories, and how are delivery outcomes associated with customer review scores and freight values?

The analysis focuses on:
- Measuring delivery time and late-delivery performance for eligible delivered orders.
- Comparing review scores for late and on-time/early delivered orders.
- Identifying state-level differences in delivery performance.
- Examining freight values across product categories.
- Understanding the geographic distribution of sellers.
- Presenting the results in a Power BI dashboard for business review.

The analysis is descriptive. Observed relationships are treated as associations and are not presented as proof of causation.

---

## 2. Dataset

**Source:** [Olist Brazilian E-Commerce Public Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The repository contains nine cleaned CSV tables:

| Table | Analytical purpose | Natural grain |
|---|---|---|
| `orders_clean` | Order status and delivery timestamps | One row per order |
| `order_items_clean` | Product, seller, price and freight details | One row per order item |
| `customers_clean` | Customer location attributes | One row per customer record |
| `payments_clean` | Payment method, sequence and value | One row per payment record |
| `reviews_clean` | Customer review scores and review details | One row per review record |
| `products_clean` | Product category and physical attributes | One row per product |
| `sellers_clean` | Seller location attributes | One row per seller |
| `geolocation_clean` | ZIP-prefix location information | One row per ZIP prefix |
| `category_translation_clean` | Portuguese-to-English category mapping | One row per category mapping |

**Important grain consideration:** An order may contain multiple items, payment records or reviews. The Python and SQL workflows summarise these one-to-many tables to order level before using them in order-level comparisons. Product-category and seller analyses remain at order-item level.

---

## 3. Tools & Technologies

| Tool | Role in the project |
|---|---|
| Python | Data inspection, cleaning, feature engineering and exploratory analysis |
| pandas | Tabular data preparation, grouping, merging and KPI calculations |
| NumPy | Numerical operations |
| Matplotlib | Exploratory charts |
| SQL / SQLite | Data-quality checks, analytical views and segmented KPI queries |
| Power BI | Interactive dashboard and business-facing performance views |
| Jupyter Notebook | Documented analysis workflow |

---

## 4. Analytical Methodology

### Python — Data preparation and exploratory analysis

The notebook:
1. Loads the nine Olist tables from the repository's `data/cleaned data/` folder or the original Kaggle input files.
2. Inspects table dimensions, data types, missing values and duplicate records.
3. Checks key uniqueness at the appropriate table grain.
4. Converts date fields before deriving delivery measures.
5. Creates delivery duration, delivery delay and late-delivery classification fields.
6. Aggregates item, payment and review records before joining them to the order-level dataset.
7. Explores delivery performance by customer state, review outcome, product category and seller state.
8. Exports the cleaned relational tables and EDA summary tables separately.

### SQL — Business analysis

The SQLite script:
- Checks source-table availability and key relationships.
- Creates an order-level analytical view.
- Creates an order-item-level analytical view.
- Aggregates payments, reviews and order items before order-level joins.
- Calculates delivery KPIs and compares review outcomes.
- Segments delivery performance by customer state.
- Examines category freight metrics and seller geography.

### Power BI — Performance monitoring

The existing Power BI report presents the analysis through four dashboard areas:

1. **Executive Overview** — high-level delivery and fulfilment indicators.
2. **Delivery Performance** — delivery outcomes, regional performance and review comparisons.
3. **Product, Freight & Seller Performance** — category freight patterns and seller geography.
4. **Data Quality & Model Overview** — data structure and model-related information.

The Power BI report is included as an existing project deliverable.

---

## 5. KPI Definitions

| KPI | Definition | Calculation grain |
|---|---|---|
| Eligible delivered orders | Delivered orders with the purchase, actual delivery and estimated delivery dates required for the analysis | Order |
| Late orders | Eligible delivered orders where actual delivery occurred after the estimated delivery date | Order |
| Late-delivery rate | Late orders divided by eligible delivered orders, multiplied by 100 | Order |
| Delivery days | Actual customer delivery timestamp minus purchase timestamp | Order |
| Delay days | Actual customer delivery timestamp minus estimated delivery timestamp | Order |
| Average freight per item | Mean freight value across order-item records | Order item |
| Total freight per order | Sum of item freight values within each order | Order |
| Average review score by delivery outcome | Mean of each order's review-score average, grouped by delivery outcome | Order |

Orders without the required delivery dates are excluded from delivery-rate calculations rather than being classified as late or on time. Review-score comparisons are descriptive and do not establish that delivery timing alone caused a review outcome.

---

## 6. Dashboard Preview

### Page 1 — Executive Overview

![Executive Overview](powerbi/overview.png)

### Page 2 — Delivery Performance

![Delivery Performance](powerbi/page%202.png)

### Page 3 — Product, Freight & Seller Performance

![Product, Freight and Seller Performance](powerbi/page%203.png)

### Page 4 — Data Quality & Model Overview

![Data Quality and Model Overview](powerbi/page%204.png)

---

## 7. Repository Structure

```text
supply-chain-delivery-performance-dashboard/
├── README.md
├── Olist_Ecommerce_Business_Problem.pdf
├── data/
│   └── cleaned data/
│       ├── customers_clean.csv
│       ├── geolocation_clean.csv
│       ├── order_items_clean.csv
│       ├── orders_clean.csv
│       ├── payments_clean.csv
│       ├── products_clean.csv
│       ├── reviews_clean.csv
│       ├── sellers_clean.csv
│       └── category_translation_clean.csv
├── notebooks/
│   └── Olist_Ecommerce_Complete_Analysis.ipynb
├── sql/
│   └── Olist_Ecommerce_SQL_Analysis.sql
├── powerbi/
│   ├── Supply Chain Delivery Performance Dashboard.pbix
│   ├── overview.png
│   ├── page 2.png
│   ├── page 3.png
│   └── page 4.png
└── reports/
    ├── Olist_Fulfilment_Delivery_Analysis_Report.pdf
    ├── Olist_Fulfilment_Delivery_Analysis_Report (1).docx
    └── Olist_Fulfilment_Delivery_Executive_Presentation.pptx
```

---

## 8. Key Analytical Considerations

- **Different table grains:** Orders, order items, payments and reviews are not interchangeable. Aggregation is required before combining one-to-many tables for order-level metrics.
- **Date eligibility:** Delivery-rate calculations require valid purchase, actual delivery and estimated delivery dates.
- **Missing values:** Missing delivery dates are not automatically treated as late or on-time.
- **Review interpretation:** Differences in average review scores are associations, not causal estimates.
- **Freight interpretation:** Freight per item and total freight per order are distinct measures and should be labelled separately.
- **Geographic interpretation:** State and seller concentration should be interpreted with the relevant order, item or seller counts.
- **Historical scope:** The dataset represents historical marketplace activity and is not a live operational feed.

---

## 9. Business Use

The analysis is designed to help an e-commerce operations team:
- Monitor delivery reliability using a clearly defined eligible-order denominator.
- Identify customer regions that may warrant further fulfilment investigation.
- Compare delivery outcomes with customer review patterns.
- Understand how freight values vary across product categories.
- Review seller distribution when assessing fulfilment network concentration.

These outputs support operational investigation and prioritisation. They should not be interpreted as proof of carrier fault, financial loss or causal impact without additional operational and cost data.

---

## 10. Project Files

- [Python analysis notebook](notebooks/Olist_Ecommerce_Complete_Analysis.ipynb)
- [SQLite analysis script](sql/Olist_Ecommerce_SQL_Analysis.sql)
- [Power BI dashboard](powerbi/Supply%20Chain%20Delivery%20Performance%20Dashboard.pbix)
- [Project report (PDF)](reports/Olist_Fulfilment_Delivery_Analysis_Report.pdf)
- [Executive presentation (PPTX)](reports/Olist_Fulfilment_Delivery_Executive_Presentation.pptx)

