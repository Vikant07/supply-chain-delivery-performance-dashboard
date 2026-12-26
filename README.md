# 🚚 Supply Chain Delivery Performance Dashboard

**End-to-End Analytics | Python · SQL · Power BI**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-SQLite-orange)](https://www.sqlite.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-DAX-yellow)](https://powerbi.microsoft.com/)

---

## 📌 Project Overview

Analyzed **99,441 e-commerce orders** from Olist Brazilian marketplace to identify delivery performance bottlenecks, optimize freight economics, and improve customer satisfaction through data-driven logistics strategies.

**Business Impact:** Uncovered **8.11% late delivery rate** costing significant customer satisfaction (1.73-point review score gap), identified high-risk regions (RJ, BA) for targeted carrier diagnostics, and revealed **71.32% seller concentration** in São Paulo creating network vulnerability.

---

## 🎯 Executive Summary

### Key Findings

| Metric | Result | Business Impact |
|--------|--------|-----------------|
| **Late Delivery Rate** | 8.11% (7,826 orders) | Material service quality issue |
| **Review Score Gap** | 4.29 vs 2.57 (on-time vs late) | 1.73-point satisfaction loss |
| **High-Risk Regions** | RJ (13.47%), BA (14.04%) | Priority for carrier diagnostics |
| **Seller Concentration** | 71.32% in São Paulo | Network vulnerability |
| **Avg Delivery Time** | 12.56 days | Baseline for improvement |

### Strategic Recommendations

1. **Immediate:** Regional carrier diagnostic for RJ and BA
2. **Short-term:** Freight optimization for high-cost categories (computers, appliances)
3. **Long-term:** Predictive late-risk model using pre-dispatch features

---

## 📊 Dataset

**Source:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

| Table | Rows | Purpose |
|-------|------|---------|
| `orders_clean` | 99,441 | Order status and delivery timestamps |
| `order_items_clean` | 112,650 | Item-level product, seller, freight details |
| `customers_clean` | 99,441 | Customer location (ZIP, city, state) |
| `payments_clean` | 103,886 | Payment type, installments, value |
| `reviews_clean` | 99,224 | Review scores and comments |
| `products_clean` | 32,951 | Product category and attributes |
| `sellers_clean` | 3,095 | Seller location |
| `geolocation_clean` | 19,015 | ZIP-prefix coordinates |
| `category_translation_clean` | 71 | Portuguese-to-English mapping |

**Time Period:** September 2016 - October 2018

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python (Pandas, NumPy)** | Data cleaning, feature engineering, EDA |
| **SQL (SQLite)** | Analytical views, KPI calculations, data validation |
| **Power BI** | Interactive dashboards, DAX measures, KPI tracking |
| **Jupyter Notebook** | Documented analytical workflow |

---

## 📈 Key Insights

### 1. Delivery Reliability

![Delivery Outcome](powerbi/01_executive_overview.png)

- **91.89%** of orders delivered on-time/early
- **8.11%** (7,826 orders) delivered late
- Late orders average **9.55 days** delay beyond estimate

### 2. Customer Satisfaction Impact

![Review Scores](powerbi/02_delivery_performance.png)

| Delivery Outcome | Avg Review Score | Orders |
|------------------|------------------|--------|
| On-time/Early | 4.29/5 | 88,644 |
| Late | 2.57/5 | 7,826 |

**Key Insight:** Late deliveries correlate with **40% lower customer satisfaction**

### 3. Regional Performance

| State | Late Rate | Eligible Orders | Priority |
|-------|-----------|-----------------|----------|
| **RJ** | 13.47% | 12,350 | 🔴 High |
| **BA** | 14.04% | 3,256 | 🔴 High |
| **SP** | 5.89% | 40,494 | 🟢 Low |

**Recommendation:** Prioritize RJ and BA for carrier/route diagnostics due to high volume + elevated late rates

### 4. Freight Economics

![Freight Analysis](powerbi/03_product_freight_seller.png)

**High-Freight Categories:**
- Computers: 48.57 per item
- Home Appliances: 44.39 per item
- Office Furniture: 40.20 per item

**Overall Metrics:**
- Total freight: 2.252M (dataset currency)
- Average per item: 19.99
- Freight as % of item sales: 16.57%

### 5. Seller Concentration

- **São Paulo:** 71.32% of all order items (80,342 items)
- **Network Risk:** Over-dependence on single region

---

## 📊 Dashboard Preview

### Page 1: Executive Overview
![Executive Overview](powerbi/01_executive_overview.png)

**KPIs Tracked:**
- Total Orders: 99,441
- Late Delivery Rate: 8.11%
- Average Delivery Days: 12.56
- Average Review Score: 4.09/5
- Total Freight Value: 2.25M

### Page 2: Delivery Performance
![Delivery Performance](powerbi/02_delivery_performance.png)

**Analysis:**
- Regional late delivery rates
- Delay band distribution
- Review scores by delivery outcome
- Monthly trends

### Page 3: Product, Freight & Seller Performance
![Product & Freight](powerbi/03_product_freight_seller.png)

**Analysis:**
- Top 10 categories by freight value
- Average freight per item by category
- Seller state concentration
- Freight vs. weight correlation

### Page 4: Data Quality & Model Overview
![Data Quality](powerbi/04_data_quality_model.png)

**Validation Results:**
- ✅ 9 source tables validated
- ✅ 100% foreign key integrity
- ✅ 99.99% delivery date coverage
- ✅ 98.11% category mapping rate

---

## 🛠️ Methodology

### Phase 1: Data Preparation (Python)
1. **Profiling:** Row counts, data types, missing values, duplicates
2. **Cleaning:** Timestamp conversion, text standardization
3. **Feature Engineering:** `delivery_days`, `delay_days`, late classification
4. **Validation:** Key integrity, relationship checks

### Phase 2: SQL Analysis (SQLite)
1. **Grain Control:** Order-level vs item-level views
2. **KPI Calculation:** Late rate, delivery time, freight metrics
3. **Segmentation:** By state, category, seller
4. **Quality Assurance:** Cross-validation with Python results

### Phase 3: Power BI Visualization
1. **Data Modeling:** Star schema with 9 tables
2. **DAX Measures:** KPI calculations, time intelligence
3. **Dashboard Design:** 4-page interactive report
4. **User Experience:** Slicers, drill-through, tooltips

---

## 📁 Project Structure

📦 supply-chain-delivery-performance-dashboard
├── 📄 README.md
├── 📄 Olist_Ecommerce_Business_Problem.pdf
├──
├── 📂 data/
│   └── 📂 cleaned data/
│       ├── 📊 customers_clean.csv (99,441 rows)
│       ├── 📊 geolocation_clean.csv (19,015 rows)
│       ├── 📊 order_items_clean.csv (112,650 rows)
│       ├── 📊 payments_clean.csv (103,886 rows)
│       ├── 📊 reviews_clean.csv (99,224 rows)
│       ├── 📊 orders_clean.csv (99,441 rows)
│       ├── 📊 products_clean.csv (32,951 rows)
│       ├── 📊 sellers_clean.csv (3,095 rows)
│       └── 📊 category_translation_clean.csv (71 rows)
├──
├── 📂 notebooks/
│   └── 📓 Olist_Ecommerce_Complete_Analysis.ipynb
├──
├── 📂 sql/
│   └── 📜 Olist_Ecommerce_SQL_Analysis.sql
├──
├── 📂 powerbi/
│   ├── 📊 Supply Chain Delivery Performance Dashboard.pbix
│   ├── 🖼️ 01_executive_overview.png
│   ├── 🖼️ 02_delivery_performance.png
│   ├── 🖼️ 03_product_freight_seller.png
│   └── 🖼️ 04_data_quality_model.png
├──
└── 📂 reports/
├── 📄 Olist_Fulfilment_Delivery_Analysis_Report.pdf
├── 📄 Olist_Fulfilment_Delivery_Analysis_Report.docx
└── 📊 Olist_Fulfilment_Delivery_Executive_Presentation.pptx
