# GlowCart | E-commerce Data Analytics
End-to-end E-commerce Data Analysis and Power BI Dashboard using synthetic data.
**Power BI | Power Query | DAX**

## Executive Summary

GlowCart is a fictional beauty and personal care e-commerce company. This project analyzes sales, customer acquisition, and order operations using three connected synthetic datasets. The goal is to turn raw business data into interactive dashboards that help management understand performance and identify areas for improvement.

## Business Problem

GlowCart needs a clear view of its sales performance and order operations. Management wants to understand which categories generate revenue, how customers are acquired, and where cancellations may be affecting the business.

This analysis focuses on identifying performance patterns and highlighting areas that require further investigation.

## Methodology

The project uses three datasets — Customers, Orders, and Order Items — containing 20,578 raw records.

- Cleaned and transformed data using Power Query.
- Removed duplicates, reviewed missing values, and standardized inconsistent categories.
- Built a relational data model using one-to-many relationships.
- Created DAX measures to calculate revenue, average order value, cancellation rate, and return rate.
- Developed two interactive Power BI dashboards.

## Skills

Power Bi: Data Cleaning · Data Transformation · Data Modeling · DAX · KPI Development · Data Visualization · Business Analysis

## Results

 ## Results

The analysis revealed key insights into GlowCart’s sales performance and order operations. Delivered revenue reached ₹17.79M, with an average order value of ₹3,317 across 5,362 delivered orders. The analysis also identified a cancellation rate of 6.91%, highlighting an opportunity to investigate order-related issues and improve operational performance.

### Executive Overview Dashboard

![Executive Overview](screenshots/01_Executive_Overview.png)

### Customer & Order Operations Dashboard

![Customer and Order Operations](screenshots/02_Customer_Order_Operations.png.png)

## Business Recommendations

- Investigate cities with higher cancellation rates to identify potential operational issues.
- Analyze cancellation patterns by payment method before introducing process changes.
- Evaluate acquisition channels alongside marketing cost data to support budget decisions.
- Review high-performing product categories and brands to identify sales opportunities.

## Next Steps

- Develop a Product & Category Performance dashboard.
- Explore repeat purchase and customer retention patterns.
- Refine recommendations using further analysis.

---

Project Resources: [Power BI Report](dashboard/GlowCart_Analysis.pbix) · [Dataset](data/) · [Business Requirements Document](documentation/GlowCart_BRD_v1_1.pdf)
