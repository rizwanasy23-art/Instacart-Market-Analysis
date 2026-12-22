# Instacart-Market-Analysis
Market and Customer Ordering Analysis using MySQL, SQL, Power BI and DAX
# Market Analysis Using SQL & Power BI

**Instacart Market Basket Analysis – Customer Ordering Patterns, Product Demand & Reorder Behaviour**

![SQL](https://img.shields.io/badge/SQL-MySQL%20Workbench-4479A1)
![Power BI](https://img.shields.io/badge/Visualization-Power%20BI-F2C811)
![Project](https://img.shields.io/badge/Type-Client%20Project-2E7D32)

---

## 1. Project Overview

This client project analyses the Instacart Market Basket dataset to understand customer purchasing behaviour, ordering patterns, product demand, and customer loyalty.

SQL (MySQL Workbench) was used for data validation, relational data analysis, and querying across multiple tables. Microsoft Power BI was used for data modelling, DAX calculations, and interactive dashboard development.

The project demonstrates an end-to-end data analytics workflow, transforming transactional data into meaningful business insights.

## 2. Project Objectives

- Analyse customer ordering patterns by hour of day and day of week.
- Identify high-performing product departments and aisles.
- Measure customer loyalty through reorder behaviour.
- Examine product distribution across departments and aisles.
- Develop interactive Power BI dashboards for business analysis.
- Apply SQL querying techniques across five relational tables.

## 3. Dataset Description

**Dataset:** Instacart Market Basket Analysis  
**Source:** DataMites Client Project Dataset

The project uses five relational tables:

| Table | Description |
|---|---|
| `orders` | Order details, user IDs, order sequence, day, hour, and days since prior order. |
| `products` | Product names and corresponding aisle and department IDs. |
| `aisles` | Aisle names and identifiers. |
| `departments` | Department names and identifiers. |
| `order_products` | Order-product relationships, cart position, and reorder information. |

### Dataset Highlights

| Metric | Value |
|---|---:|
| Orders table records | 693,263 |
| Order-product records analysed in Power BI | 1,048,575 |
| Unique users | 63,100 |
| Raw product records | 49,688 |
| Matched products | 49,355 |
| Unmatched product records | 333 |
| Departments | 21 |
| Aisles | 134 |
| Reorder rate | 59.85% |

> **Data note:** The project presentation lists approximately 1.38M order-product rows, while the Power BI model contains 1,048,575 (Excel's data row limit). The data may have been truncated during preparation, so Power BI results should be interpreted as based on the loaded records.

## 4. Tools & Technologies

| Tool | Application |
|---|---|
| SQL – MySQL Workbench | Data validation, multi-table JOINs, aggregation, and analysis |
| Microsoft Power BI Desktop | Data modelling, DAX measures, KPI reporting, and dashboard development |
| DAX | Calculations and analytical measures |

**Key Skills:** SQL Joins · Data Cleaning · Data Validation · Exploratory Data Analysis · Data Modelling · DAX · Data Visualization · Business Insights

## 5. Project Workflow

The project followed these stages:

1. **Data Preparation:** Imported CSV files into SQL and checked data consistency.
2. **Data Validation:** Verified relationships between tables and identified unmatched product records.
3. **SQL Analysis:** Analysed customer ordering patterns, department performance, product popularity, and reorder behaviour.
4. **Data Modelling:** Imported the tables into Power BI and established relationships.
5. **Dashboard Development:** Created DAX measures and designed three interactive dashboard pages.
6. **Business Analysis:** Interpreted findings and developed recommendations to support business decisions.

**Workflow:**

`CSV Files → SQL Import → Data Validation → SQL Analysis → Power BI Data Model → DAX Measures → Dashboard → Business Insights`

## 6. SQL Analysis

SQL was used to explore the data and answer important business questions.

Key techniques included:

- Multi-table JOINs to combine related datasets.
- GROUP BY and aggregate functions to summarise transactions.
- COUNT and SUM to analyse order and product frequencies.
- ORDER BY to rank products and departments.
- Data validation to identify unmatched records.

### Example 1: Orders by Hour

```sql
SELECT
    order_hour_of_day,
    COUNT(*) AS total_orders
FROM orders
GROUP BY order_hour_of_day
ORDER BY order_hour_of_day;
```

### Example 2: Top Reordered Products

```sql
SELECT
    p.product_name,
    SUM(opt.reordered) AS reorder_count
FROM order_products_train opt
JOIN products p
    ON opt.product_id = p.product_id
GROUP BY p.product_name
ORDER BY reorder_count DESC
LIMIT 10;
```

*Note: `order_products_train` is the MySQL table holding the order-product data.*

### Top Reordered Products

| Rank | Product | Reorder Count |
|---|---|---:|
| 1 | Banana | 12,461 |
| 2 | Bag of Organic Bananas | 10,053 |
| 3 | Organic Strawberries | 6,506 |
| 4 | Organic Baby Spinach | 6,120 |
| 5 | Organic Avocado | 4,705 |

## 7. Power BI Dashboard

Three interactive dashboard pages were developed to present the analysis.

### Page 1 – Executive Business Overview

Provides a high-level view of customer activity, ordering trends, department performance, and reorder behaviour.

![Executive Business Overview](3.%20Dashboard/Market_Analysis_page1.jpg)

### Page 2 – Customer & Product Insights

Explores product distribution, department and aisle performance, product variety, and reorder behaviour.

![Customer and Product Insights](3.%20Dashboard/Market_Analysis_page-2.jpg)

### Page 3 – Transaction-Level Analysis

Provides detailed order and product information to support operational analysis and transaction-level verification.

![Transaction-Level Analysis](3.%20Dashboard/Market_Analysis_page-3.jpg)

## 8. Key Business Insights

- **Ordering Patterns:** Customer activity is concentrated between 10 AM and 3 PM, with the dashboard showing a peak around 2 PM.
- **Weekly Trends:** Day 0 (interpreted as Sunday) records the highest order volume in the dashboard, at approximately 74K.
- **Customer Loyalty:** Approximately 59.85% of purchased items are reorders.
- **Department Performance:** Produce leads with approximately 0.31 million order-product records.
- **Product Variety:** Personal Care has the widest product range, with approximately 6.5K products, but does not lead in order volume.
- **Product Demand:** Banana is the most reordered product, with 12,461 reorders.

## 9. Business Recommendations

1. **Improve Operational Planning:** Align fulfilment capacity with peak shopping hours and high-demand days.
2. **Target Promotions:** Use customer ordering patterns to plan relevant promotional campaigns.
3. **Optimise Inventory:** Prioritise stock availability in high-volume departments such as Produce.
4. **Improve Customer Retention:** Use reorder behaviour to support personalised reminders and repeat purchases.
5. **Improve Product Data Quality:** Review unmatched product records to strengthen categorisation and reporting accuracy.
6. **Support Early Customers:** Test guided onboarding during initial orders and measure its effect on customer retention.

## 10. Challenges Faced

- **Large Dataset:** Working with a large volume of transactional records.
- **Multi-table JOINs:** Combining related datasets using appropriate keys.
- **Data Quality:** Identifying and filtering out 333 unmatched product records.
- **DAX Accuracy:** Developing and validating analytical measures.
- **Data Consistency:** Comparing SQL outputs with Power BI results.
- **Dashboard Design:** Presenting analytical information in a clear and understandable format.

## 11. Future Scope

Potential extensions of this project include:

- Customer segmentation.
- Demand forecasting.
- Predictive reorder analysis.
- Product recommendation systems.
- Inventory optimisation.
- Real-time dashboard integration.

## 12. Project Files

The repository contains the following project documentation and dashboard screenshots:

```text
Instacart-Market-Analysis/
│
├── 3. Dashboard/
│   ├── Market_Analysis_page1.jpg
│   ├── Market_Analysis_page-2.jpg
│   ├── Market_Analysis_page-3.jpg
│   └── README.md
│
├── Market_Analysis_Presentation.pptx
├── Market_analysis.Report.docx
└── README.md
```

## 13. Conclusion

This project demonstrates an end-to-end data analytics workflow using SQL and Power BI. By analysing customer orders, product demand, and reorder behaviour, the project identifies meaningful purchasing patterns and business insights.

The findings provide a foundation for improving inventory planning, operational efficiency, marketing strategies, and customer retention.

---

**Project Type:** Client Project  
**Tools:** SQL (MySQL Workbench), Power BI, DAX  
**Author:** Syed Rizwana
