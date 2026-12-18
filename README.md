# Amazon India Sales Dashboard

**Student:** V Priya  
**Tool Used:** Microsoft Excel  
**Project Type:** Sales Data Analysis and Visualization

---

## 1. Project Overview

The Amazon India Sales Dashboard is an Excel-based data analysis project developed to analyse sales and profit performance across different product categories, payment methods, fulfilment methods and Indian states.

The main objective of this project is to understand business performance, identify sales trends, analyse customer order behaviour and monitor returns and cancellations.

The dashboard provides an interactive view of important business KPIs and helps identify opportunities to improve sales performance and profitability.

## 2. Dataset

The project uses the Amazon India Sales Dataset.

**Dataset Information:**
- Total Records: 10,000
- Total Columns: 13
- Date Range: 1 January 2024 – 30 August 2026
- File Format: CSV

**Dataset contains the following information:**
- Order ID and order date
- Product category and product name
- Quantity and unit price
- Discount percentage
- Sales and profit
- Payment method
- Fulfilment method
- Order status
- Shipping state

The dashboard analyses overall sales performance, monthly trends, product categories, top products, order status, payment methods, fulfilment performance and state-wise performance.

## 3. Data Preparation

Data preparation was performed to improve the accuracy and reliability of the analysis.

**Data Cleaning Steps:**
- Checked the dataset for missing values.
- Checked duplicate records and duplicate Order IDs.
- Verified date formats and the available date range.
- Checked numerical fields such as sales, profit and quantity.
- Reviewed the order status, payment method and fulfilment fields.

**Calculated Fields:**
- Month-Year: Created to analyse monthly sales and profit trends.
- Net Sales: Used to analyse sales after excluding cancelled and returned orders.

**Treatment of Cancelled and Returned Orders:**

Cancelled and returned orders were considered separately during order-status analysis.

Their combined count is 985 orders, representing 9.85% of total orders, with an associated sales value of approximately ₹1.56 Cr.

These values are excluded from Net Sales to understand the sales remaining after cancellations and returns.

## 4. KPI Definitions

The dashboard includes the following Key Performance Indicators (KPIs):

| KPI | Formula | Result |
|---|---|---:|
| Total Sales | Sum of all order sales | ₹15.58 Cr |
| Total Profit | Sum of all profit values | ₹3.32 Cr |
| Profit Margin | (Total Profit / Total Sales) × 100 | 21.29% |
| Average Order Value | Total Sales / Total Orders | ₹15,579 |
| Return Rate | (Returned Orders / Total Orders) × 100 | 4.85% |
| Cancellation Rate | (Cancelled Orders / Total Orders) × 100 | 5.00% |
| Net Sales | Total Sales − Cancelled and Returned Sales | ₹14.01 Cr |

## 5. Dashboard Preview

The following screenshot shows the Amazon India Sales Dashboard developed using Microsoft Excel.

![Amazon India Sales Dashboard](screenshots/Dashboard.png)

**Dashboard PDF:** [Click here to view the full dashboard](screenshots/Dashboard.pdf)

**Dashboard Features:**
- Overall sales and profit KPI cards
- Monthly sales and profit trend analysis
- Category-wise sales and profit analysis
- Top 10 products by sales
- Order status distribution
- Payment method analysis
- Fulfilment performance analysis
- State-wise sales, profit and order analysis

## 6. Key Findings

1. **Category Performance:** Electronics & Mobiles contributes approximately 79.32% of total sales, making it the largest sales category. Pantry & Groceries contributes approximately 0.98%.

2. **Profitability:** The overall profit margin is approximately 21.29%, with total profit of ₹3.32 Cr against total sales of ₹15.58 Cr.

3. **Order Status:** Approximately 81.47% of orders are delivered, while 5% are cancelled and 4.85% are returned.

4. **Payment Performance:** UPI contributes approximately 50.40% of total sales. Net Banking has the highest return rate at approximately 6.05%.

5. **Regional and Fulfilment Performance:** Maharashtra, Karnataka and Delhi together contribute approximately 49% of total sales. Amazon FBA contributes approximately 69% of total sales.

## 7. Recommendations

1. **Improve Category Performance:** Maintain sufficient inventory and focus on promotional strategies for high-performing categories such as Electronics & Mobiles. Explore targeted offers to improve sales in lower-performing categories.

2. **Reduce Returns and Cancellations:** Improve product descriptions, product quality checks and delivery processes. Pay special attention to fulfilment methods with higher cancellation rates.

3. **Strengthen Regional Sales:** Continue focusing on major sales-contributing states while developing targeted marketing strategies to improve sales in lower-performing regions.

## 8. How to Use the Dashboard

The dashboard contains interactive slicers that allow users to filter and analyse the data.

**Available Filters:**

- **Category:** Filter sales and profit by product category.
- **Payment Method:** Compare performance across different payment methods.
- **Order Status:** Analyse delivered, shipped, cancelled and returned orders.

Users can select different slicer options to view specific results. Clearing the filters restores the overall dashboard view.

## 9. Limitations

- Detailed customer information is not available in the dataset.
- Marketing and advertising expenses are not included.
- Product-level cost breakdowns are not available.
- Shipped orders are not necessarily confirmed as delivered.
- Profit analysis depends on the profit values provided in the original dataset.

Therefore, the project mainly focuses on sales, profit, order status, payment methods, fulfilment and geographical performance.

---

## Conclusion

The Amazon India Sales Dashboard provides a consolidated view of sales and profit performance through interactive visualizations and business KPIs.

The analysis helps identify high-performing product categories, understand order status, monitor payment and fulfilment performance, and recognize regional sales patterns.

This project demonstrates the use of Microsoft Excel for data preparation, analysis, KPI calculation, PivotTables, charts and interactive dashboard development.
