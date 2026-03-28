# Olist E-commerce Power BI Dashboard

# Project Overview
This project is an end-to-end Business Intelligence solution built using PostgreSQL + Power BI on the Olist e-commerce dataset.

It covers:
- Data ingestion (CSV → PostgreSQL)
- Data modeling (Fact & Dimension views)
- Data transformation (SQL + DAX)
- Interactive dashboards (Power BI)

---

# Key Insights
- Total Revenue: 14.21M
- Total Orders: ~99K
- Customers: ~95K
- Average Rating: 4.03
- YoY Growth: 2.53%

---

# Architecture
CSV Files → PostgreSQL → BI Views → Power BI → Dashboard

---

# Data Model
### Fact Table
- bi_fact_sales

# Dimensions
- Product
- Customer
- Date (DimDate)
- Seller

---

# Tech Stack
- PostgreSQL
- Power BI
- SQL, DAX

---

# Dashboard Pages
1. Executive Overview  
2. Sales Trends  
3. Category & Product  
4. Customer Geo  
5. Delivery & Logistics  
6. Reviews  
7. Payments  
8. Sellers  

---

# Key DAX Measures
Revenue = SUM(price)  
Orders = DISTINCTCOUNT(order_id)  
Customers = DISTINCTCOUNT(customer_unique_id)  
AOV = Revenue / Orders  

---

# Steps
1. Load CSV into PostgreSQL  
2. Create tables & relationships  
3. Build BI views  
4. Connect Power BI  
5. Create DAX  
6. Build dashboards  

---

# Optimization
- Indexing
- BI Views
- Optimized DAX

---

# Use Cases
- Sales analysis
- Customer insights
- Delivery tracking
- Payment analysis

---

# Author
Pradeep Singh
