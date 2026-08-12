# Ecom-Express-PowerBI-Dashboard
Power BI dashboard analyzing e-commerce sales, revenue trends, and cancellation rates.
# Ecom Express - Power BI Sales & Revenue Dashboard

## 📌 Project Overview
This project is an interactive Power BI dashboard designed for an e-commerce platform, "Ecom Express." The dashboard analyzes high-level sales metrics, product category performance, regional revenue distribution, and tracks a critical business issue: revenue lost to order cancellations. 

The dataset covers transactions from **January 1, 2024, to November 6, 2024**.

## 📊 Dashboard Snapshot
![Ecom Express Dashboard](Ecom%20Express%20Dashboard.png)

## 💡 Key Business Insights
Based on the dashboard visualizations, several critical business insights can be drawn:

*   **Massive Revenue Loss:** While the total recorded revenue is strong at **$1.25 billion**, the business suffered a massive **$525.42 million in lost revenue** due to cancellations.
*   **Alarming Cancellation Rate:** The cancellation rate sits at an alarming **29.72%** across 15.69K total orders. Investigating the root cause of these cancellations (e.g., shipping delays, inventory issues, payment gateway failures) is the highest priority.
*   **Top Performing Categories:** The business is heavily driven by high-ticket electronics, with **Laptops and Mobiles** leading the revenue generation by a wide margin.
*   **Top Products:** The **MacBook Air and OnePlus 9** are the top-selling individual products, each generating roughly $0.14 billion in revenue.
*   **Regional Dominance:** The western and northern regions of India dominate sales, with **Maharashtra, Gujarat, and Rajasthan** being the top three states for revenue.
*   **Concerning Q4 Trend:** The Revenue by Year and Quarter chart shows a relatively stable performance from Jan to Jul 2024 (averaging ~$0.37bn), but indicates a **severe drop towards October 2024** ($0.14bn). 

## 🛠️ Data Modeling & DAX Calculations
*(Note: Below are the core DAX measures created to build the KPI cards in this dashboard)*

**1. Total Revenue**
```dax
Total Revenue = SUM(Sales_Data[Revenue])
Total Orders = DISTINCTCOUNT(Sales_Data[OrderID])
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
Lost Rev Cancellation = CALCULATE(SUM(Sales_Data[Revenue]), Sales_Data[OrderStatus] = "Cancelled")
Cancellation Rate = 
DIVIDE(
    CALCULATE(COUNT(Sales_Data[OrderID]), Sales_Data[OrderStatus] = "Cancelled"),
    [Total Orders],
    0
)
