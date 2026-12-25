# Amazon India Sales Dashboard
**Student:** Ayushkanti Roy  | **Tool used:** Excel

## 1. Project Overview

The project focuses on analysing Amazon India sales data to understand the company's sales performance, profitability, customer purchasing patterns and order status. The dashboard is designed for business managers and sales analysts to monitor important KPIs, identify top-performing product categories and make better business decisions using interactive visualizations.

## 2. Dataset

The dataset contains **10,000 records and 13 columns**.

- **Date Range:** 1 January 2024 – 30 August 2026.
- **Source:** Amazon India Sales Dataset (Excel).

The dataset contains the following information:
- Order ID and Order Date
- Product and Category
- Quantity and Unit Price
- Discount Percentage
- Total Sales and Profit
- Payment Method
- Fulfillment Method
- Order Status
- Shipping State

The project covers the following analysis objectives:
1. Overall sales performance and KPIs.
2. Category-wise sales, profit and quantity analysis.
3. Order status, cancellation and return analysis.
4. Payment method, fulfillment and state-wise performance.

## 3. Data Preparation

The following data preparation checks were performed:

- Checked missing values: No missing values found.
- Checked duplicate records: No duplicate records found.
- Checked Order IDs: No duplicate Order IDs found.
- Checked data types of dates, numbers and text fields.
- Used the existing Total_Sales_INR and Profit_INR fields for calculations.

**Fields used/created:**
- Month-Year: Used for monthly sales analysis.
- Total Sales: Sum of Total_Sales_INR.
- Total Profit: Sum of Profit_INR.
- Profit Margin: Total Profit divided by Total Sales.
- Return Rate: Returned Orders divided by Total Orders.
- Cancellation Rate: Cancelled Orders divided by Total Orders.

**Treatment of Cancelled and Returned Orders:**

Cancelled and returned orders were retained for order-status analysis. Their recorded profit is zero in the dataset. They were not removed from the original dataset so that cancellation and return performance could be analysed separately.

## 4. KPI Definitions

- **Total Sales:** Sum of Total_Sales_INR = ₹15,57,89,893.89
- **Total Profit:** Sum of Profit_INR = ₹3,31,67,008.49
- **Profit Margin %:** (Total Profit / Total Sales) × 100 = 21.29%
- **Total Orders:** 10,000
- **Total Units Sold:** 24,926
- **Average Order Value:** Total Sales / Total Orders = ₹15,578.99
- **Return Rate %:** (Returned Orders / Total Orders) × 100 = 4.85%
- **Cancellation Rate %:** (Cancelled Orders / Total Orders) × 100 = 5.00%

## 5. Dashboard Preview
<img width="1197" height="632" alt="Amazon Dashboard" src="https://github.com/user-attachments/assets/6e05bda6-761b-486d-87f9-c0889e2fe940" />

## 6. Key Findings

1. Electronics & Mobiles is the highest-performing category, contributing approximately 79.32% of total sales.
2. UPI is the most popular payment method, contributing approximately 50.40% of total sales.
3. Amazon (FBA) fulfillment contributes approximately 69.02% of total sales.
4. Maharashtra has the highest state-wise sales, generating approximately ₹2.96 crore.
5. The dataset records 8,147 delivered orders, representing 81.47% of total orders.

## 7. Recommendations

1. Focus on Electronics & Mobiles because it contributes the largest share of total sales.
2. Improve the cancellation and return management process to reduce unsuccessful orders and improve customer satisfaction.
3. Continue supporting UPI payments because it contributes the highest share of sales.
4. Strengthen sales and marketing strategies in high-performing states such as Maharashtra and Karnataka.

## 8. How to Use the Dashboard

The dashboard contains interactive slicers and filters that allow users to analyse sales data based on different categories.

- **Date/Month-Year:** Filter sales performance by a selected time period.
- **Category:** View sales and profit for individual product categories.
- **Payment Method:** Analyse sales according to different payment methods.
- **Order Status:** Filter delivered, shipped, cancelled and returned orders.
- **Fulfillment:** Compare Amazon FBA, Merchant FBM and Seller Flex.
- **Ship State:** Analyse geographical sales performance.

Users can select or change filters to dynamically update the dashboard visualizations and KPI values.

## 9. Limitations

- The dataset contains only the provided Amazon India sales records.
- Customer-level information is not available for analysing individual customer behaviour.
- The dataset does not provide advertising costs or marketing expenditure.
- The analysis is based on historical sales data and does not predict future sales.
- The reasons behind cancellations and returns are not provided in the dataset.
