# Olist E-commerce Fulfilment & Delivery Performance — Project Report

## Executive summary

This project evaluates delivery reliability, customer experience, regional variation, freight economics and seller concentration using the Olist Brazilian E-Commerce Public Dataset. The central result is that **7,826 of 96,470 eligible delivered orders were late (8.11%)**. Late orders had a lower order-level average review score (2.57/5) than on-time/early orders (4.29/5), a 1.73-point difference. This is an association, not proof of causation.

## Business problem

What factors are associated with late delivery, freight cost variation and customer review scores in an e-commerce fulfilment operation? The analysis quantifies service outcomes, identifies where performance varies, and creates a defensible shortlist for operational investigation. It does not establish process-level root causes.

## Objectives

- Measure eligible delivered orders, delivery duration, late orders and on-time/early performance.
- Compare review outcomes across delivery cohorts and review coverage.
- Identify customer-state differences with supporting order counts.
- Measure freight at item and order grain and compare categories.
- Assess seller geography and item-volume concentration.
- Validate grain, keys, missingness and tested relationships.

## Dataset scope

The analysis uses nine cleaned relational tables covering purchase dates from 04 September 2016 to 17 October 2018 (25 distinct purchase months).

| Cleaned table | Rows | Natural grain |
|---|---:|---|
| orders_clean | 99,441 | One row per order |
| customers_clean | 99,441 | One row per customer record |
| order_items_clean | 112,650 | One row per order_id + order_item_id |
| payments_clean | 103,886 | One row per order_id + payment_sequential |
| reviews_clean | 99,224 | Review record; multiple reviews can relate to an order |
| products_clean | 32,951 | One row per product_id |
| sellers_clean | 3,095 | One row per seller_id |
| geolocation_clean | 19,015 | One row per aggregated ZIP-prefix lookup |
| category_translation_clean | 71 | One row per category mapping |

## Power BI dashboard evidence

The Power BI report is presented as four separate page screenshots, replacing the need for a single full-screen composite image. The images below are the repository's current page assets.

### Page 1 — Executive Overview
![Executive Overview](../powerbi/overview.png)

### Page 2 — Delivery & Logistics Performance
![Delivery and Logistics Performance](../powerbi/page%202.png)

### Page 3 — Product, Freight & Seller Performance
![Product, Freight and Seller Performance](../powerbi/page%203.png)

### Page 4 — Data Quality, Governance & Model Overview
![Data Quality, Governance and Model Overview](../powerbi/page%204.png)

**Visual QA:** Page 4's missing-value chart currently checks selected key columns, not every column. Its 95.95% category mapping is based on 71 mapped and 3 unmapped distinct category labels; the 98.11% figure elsewhere is product-row coverage. The review KPI denominator also differs and should be labelled. These distinctions are documented to avoid treating different grains as equivalent.

## Methodology

1. Profile row counts, data types, missingness, duplicates, candidate keys and tested relationships.
2. Convert timestamps and derive delivery_days, delay_days and late-delivery classification.
3. Aggregate order items, payments and reviews before joining to order-level analysis.
4. Use Python/pandas and SQLite for descriptive analysis and KPI reconciliation.
5. Retain the nine relational table grains for Power BI reporting.

## Data quality and validation

| Check | Observed result |
|---|---|
| Full-row duplicates | 0 across all nine tables |
| Candidate keys | 0 duplicates for customer_id, order_id, product_id and seller_id |
| Composite keys | 0 duplicates for (order_id, order_item_id) and (order_id, payment_sequential) |
| Tested relationships | 0 orphan orders-to-customers; 0 orphan order-items-to-orders/products/sellers |
| Delivery timestamp eligibility | 96,470 / 96,478 delivered orders = 99.99% |
| Product category mapping | 98.11% of product rows have a non-null translated category |
| Customer ZIP match | 99.72%; ZIP-prefix lookup coverage, not route distance |
| Review order coverage | 98,673 / 99,441 = 99.23% |

Missingness must be interpreted in context. Orders include 2,965 rows with missing actual-delivery timestamps and derived delivery fields, mainly because they are not delivered; only 8 delivered orders lack at least one delivery KPI timestamp. Review score is complete, while review titles (87,656) and comment messages (58,247) are optional text fields. Products have 610 rows with missing product category and two rows missing physical metadata fields.

## KPI definitions and results

| KPI | Definition | Result |
|---|---|---:|
| Unique orders | Distinct order_id | 99,441 |
| Delivered orders | order_status = delivered | 96,478 |
| Eligible delivered orders | Valid purchase, actual delivery and estimated delivery timestamps | 96,470 |
| Late delivered orders | delay_days > 0 | 7,826 |
| Late delivery rate | Late / eligible delivered | 8.11% |
| On-time / early | delay_days <= 0 / eligible delivered | 88,644 (91.89%) |
| Average delivery duration | Actual delivery - purchase timestamp | 12.56 days |
| Average delay vs estimate | Actual - estimated delivery timestamp | -11.18 days |
| Average delay among late orders | Actual - estimated date, late cohort | +9.55 days |
| Overall review score | Mean across review records | 4.09 / 5 |
| Review score by delivery outcome | Mean of per-order review mean in each cohort | 4.29 on-time/early; 2.57 late |
| Average freight per item | Mean freight_value across all item rows | 19.99 |
| Average freight per eligible delivered order | Sum item freight per order, averaged over eligible delivered orders | 22.79 |
| Freight / item sales | Sum freight_value / sum price | 16.57% |

Reconciliation: 8.11% is used instead of an older 6.77% narrative value that is not reproduced by the documented denominator. The 4.09 review KPI is a raw review-record mean; 4.16 is the equal-weighted mean of order-level review averages. Total freight 2.252M covers all order items; 2.198M refers to delivered items only. The executive “113K Total Orders” metric represents 112,650 order-item rows, while unique orders equal 99,441.

## Key findings

### Delivery reliability

Of 96,470 eligible delivered orders, 7,826 were late and 88,644 were on time/early. Late orders averaged 9.55 days after the estimate and 31.52 days from purchase to delivery; on-time/early orders averaged 10.88 days from purchase to delivery.

### Customer experience

The order-level average review score was 4.29 for on-time/early orders and 2.57 for late orders. The 1.73-point gap supports treating delivery reliability as a customer-experience signal, but does not show that lateness alone caused a lower rating.

### Regional exposure

- Alagoas (AL): 23.93% late across 397 eligible orders.
- Maranhão (MA): 19.67% across 717 eligible orders.
- Rio de Janeiro (RJ): 13.47% across 12,350 eligible orders (1,664 late).
- Bahia (BA): 14.04% across 3,256 eligible orders.
- São Paulo (SP): 5.89% across 40,494 eligible orders.

RJ and BA are appropriate first diagnostics because high rates overlap with material order volume. AL and MA have higher observed rates but smaller cohorts.

### Freight and seller concentration

Across 112,650 item records, total freight equals 2.252M dataset currency units, average freight per item is 19.99 and freight equals 16.57% of item sales. Among delivered items, computers averaged 48.57 freight units over 199 items; home_appliances_2 averaged 44.39 over 231; office_furniture averaged 40.20 over 1,668.

São Paulo sellers contributed 80,342 order items (71.32%) across 1,849 sellers. This informs seller-origin and destination-lane investigation but does not prove seller location caused delay.

## Power BI review

The four supplied Power BI screenshots cover Executive Overview, Delivery & Logistics Performance, Product/Freight/Seller Performance, and Data Quality/Model Overview. The first three broadly align with the validated analysis when KPI grain is made explicit. The Data Quality page still requires QA: repeated 0.57M row bars are a sum of all nine table row counts (569,774), not individual table counts; its repeated missing-count chart is also not valid per-table audit evidence. Repair those visuals before presenting them as quality certification. The isolated monthly late-rate spike also requires denominator and filter-context validation. PBIX and DAX definitions were not supplied, so screenshots do not support a full model audit.

## Root-cause assessment and limitations

The data can identify patterns, not verified causes. Plausible explanations to test include route distance, carrier transit performance, seller dispatch timing, handling requirements for heavier products and promised-ETA accuracy. Missing evidence includes carrier identifiers/service level, warehouse pick-pack timestamps, carrier handover/first scans, route distance, transfer events, delivery exceptions, inventory availability and promised-ETA history. ZIP-prefix geolocation is approximate, the data is historical, freight currency is not externally confirmed, and review associations are observational.

## Recommendations

1. **KPI governance (P1):** publish weekly eligible count, late count/rate, delivery duration, delay duration and review coverage.
2. **Regional diagnostics (P1):** investigate RJ and BA with carrier, seller state, origin-destination pair, distance, dispatch-to-handover and promised lead time.
3. **Freight diagnostics (P2):** compare category freight with weight/dimensions, item price, region and carrier tariff.
4. **Seller network (P2):** map seller origin to customer destination and compare transit results on high-volume lanes.
5. **Risk model readiness (P3):** capture operational events first, then time-split train/test and compare to a simple baseline; avoid post-delivery leakage.

No guaranteed savings, ROI or delivery improvement is claimed; benefits require a controlled pilot with a documented baseline.

## Notebook and reproducibility note

The notebook uploaded in this review has 41 cells and identifies a different Kaggle dataset (bytadit/ecommerce-order-dataset) with five inputs (Customers, Orders, OrderItems, Payments and Products). It is not the nine-table Olist analysis notebook. It has no saved outputs and its raw Kaggle inputs were not supplied; it was code-reviewed only, not executed end-to-end. It must not be presented as execution evidence for the Olist figures. The Olist results in this report follow the reviewed analysis and its documented cleaned-table / SQLite reconciliation.

## Conclusion

The dataset shows 91.89% on-time/early delivery alongside an 8.11% late cohort. Late orders had much lower order-level average review scores. Regional rate-and-volume differences, freight-heavy categories and seller concentration provide a practical investigation shortlist. The evidence supports standardised KPIs and targeted diagnostics, not causal attribution or quantified benefits.