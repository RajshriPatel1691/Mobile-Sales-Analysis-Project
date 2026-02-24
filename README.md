# 📊 Mobile Sales Analysis Dashboard – Power BI

## 📌 Project Overview

This Power BI dashboard provides a comprehensive analysis of mobile sales performance across brands, models, cities, and payment methods.

The report focuses on identifying sales trends, customer behavior patterns, and business insights using interactive visualizations and DAX measures.

---

## 🎯 Objective

- Analyze overall mobile sales performance
- Identify top-performing brands and models
- Track monthly and daily trends
- Evaluate city-wise performance
- Analyze transaction and payment behavior

---

## 📊 Key KPIs

- Total Sales: 769M
- Total Quantity Sold: 19K
- Total Transactions: 4K
- Avg Sales per Transaction: 40K

---

## 🛠 Tools Used

- Power BI
- DAX
- Data Modeling
- Power Query
- Excel Dataset

---

## 🧠 DAX Measures Implemented

```DAX
Total Sales = 
SUMX(
    Mobile_Sales_Data,
    Mobile_Sales_Data[Units Sold] * Mobile_Sales_Data[Price Per Unit]
)

Total Quantity = 
SUM(Mobile_Sales_Data[Units Sold])

Transactions = 
COUNTROWS(Mobile_Sales_Data)

Avg Sales per Transaction = 
DIVIDE([Total Sales], [Transactions])
```

---

## 📈 Dashboard Insights

- Monthly quantity trend shows fluctuation in sales.
- Certain mobile models generate higher revenue.
- UPI and card payments dominate transactions.
- Metro cities contribute significantly to total sales.
- Majority of customers give 4 or 5-star ratings.

---

## 📂 Dataset Fields

- Date
- Brand
- Mobile Model
- Units Sold
- Price Per Unit
- City
- Payment Method
- Customer Rating

---

## 📷 Dashboard Preview


![Mobile Sales Dashboard](Mobile_Sales_Analysis_PowerBI/Mobile_Sales_dashboard.png)

---

## 📌 Conclusion

This project demonstrates:

- Strong DAX understanding
- Row-level calculation using SUMX
- Business KPI design
- Clean and structured dashboard layout
- Interactive reporting capability

Suitable for:
- Data Analyst
- Power BI Developer
- Business Intelligence roles

---

## 👩‍💻 Created By

Rajshri Patel  
Aspiring Data Analyst
