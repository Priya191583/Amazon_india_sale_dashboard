# Amazon India Sales Dashboard

**Student:** V Priya  
**Tool Used:** Microsoft Excel

## 1. Project Overview

The Amazon India Sales Dashboard is an Excel-based data analysis project designed to understand sales and profit performance across different product categories, payment methods, fulfilment methods and Indian states.

The dashboard helps analyse business performance, identify sales trends, monitor cancelled and returned orders, and find opportunities to improve sales and profitability.

## 2. Dataset

- **Total Records:** 10,000
- **Total Columns:** 13
- **Date Range:** 1 January 2024 – 30 August 2026
- **Data Source:** Amazon India Sales Dataset

The dataset contains information about:
- Order ID and order date
- Product category and product name
- Quantity and unit price
- Discount percentage
- Total sales and profit
- Payment method
- Fulfilment method
- Order status
- Shipping state

The dashboard covers overall sales performance, monthly trends, category and product analysis, order status, returns, cancellations, payment methods, fulfilment methods and state-wise performance.

## 3. Data Preparation

The following data preparation steps were performed:

- Checked missing values in the dataset.
- Checked duplicate records and duplicate Order IDs.
- Verified the date column and date range.
- Checked numerical fields such as sales, profit and quantity.
- Created a Month-Year field for monthly sales analysis.
- Created a Net Sales field to analyse sales after excluding cancelled and returned orders.

**Treatment of Cancelled and Returned Orders:**

Cancelled and returned orders account for 985 orders (9.85% of total orders). Their combined sales value is approximately ₹1.56 Cr.

These orders are included in Total Sales (gross sales) but excluded from Net Sales. This helps show the difference between recorded sales and sales remaining after cancellations and returns.

## 4. KPI Definitions

The dashboard uses the following KPIs:

- **Total Sales:** Sum of all order sales amounts = ₹15.58 Cr.
- **Total Profit:** Sum of all profit amounts = ₹3.32 Cr.
- **Profit Margin %:** (Total Profit / Total Sales) × 100 = 21.29%.
- **Average Order Value (AOV):** Total Sales / Total Orders = ₹15,579.
- **Return Rate %:** (Returned Orders / Total Orders) × 100 = 4.85%.
- **Cancellation Rate %:** (Cancelled Orders / Total Orders) × 100 = 5.00%.
- **Net Sales:** Total Sales excluding cancelled and returned order values = ₹14.01 Cr.

## 5. Dashboard Preview
The following image shows the Amazon India Sales Dashboard created using Microsoft Excel.

[View Full Dashboard](screenshots/Dashboard.pdf)

The dashboard includes:
- Sales and profit KPI cards
- Monthly sales and profit trends
- Category-wise sales and profit
- Top 10 products
- Order status distribution
- Payment method analysis
- Fulfilment performance
- State-wise sales and profit analysis

## 6. Key Findings

1. **Category Performance:** Electronics & Mobiles contributes approximately 79.32% of total sales, making it the largest sales category. Pantry & Groceries contributes approximately 0.98%.

2. **Profitability:** The overall profit margin is 21.29%. Sales volume is an important driver of total profit across categories.

3. **Order Status:** 81.47% of orders are delivered, while 5% are cancelled and 4.85% are returned. Cancelled and returned orders account for approximately ₹1.56 Cr in sales value.

4. **Payment Analysis:** UPI contributes approximately 50.40% of total sales. Net Banking has the highest return rate at approximately 6.05%.

5. **Fulfilment Performance:** Amazon FBA contributes approximately 69% of total sales. Seller Flex has the highest cancellation rate at approximately 6.31%.

6. **State and Monthly Performance:** Maharashtra, Karnataka and Delhi together contribute approximately 49% of total sales. Average monthly sales in 2026 are approximately 8% higher than in 2025.

## 7. Recommendations

1. **Focus on High-Performing Categories:** Maintain product availability and improve promotional strategies for Electronics & Mobiles. Explore bundles and targeted promotions to increase sales in lower-performing categories.

2. **Reduce Returns and Cancellations:** Improve product descriptions, quality checks and delivery processes, particularly for Seller Flex and Merchant fulfilment orders.

3. **Improve Regional Sales:** Focus on Maharashtra, Karnataka and Delhi while exploring marketing opportunities in states with lower sales.

## 8. How to Use the Dashboard

The dashboard contains interactive slicers for:

- **Category:** Filter sales and profit by product category.
- **Payment Method:** Analyse performance across different payment methods.
- **Order Status:** View delivered, shipped, cancelled and returned orders.

Select a slicer option to filter the dashboard. Use the clear-filter option to restore the complete dashboard view.

## 9. Limitations

- The dataset does not contain detailed customer information.
- Marketing and advertising expenses are not available.
- Product-level cost breakdowns are not available.
- Shipped orders are not yet confirmed as delivered.
- Profit analysis is based on the profit values provided in the dataset.

Therefore, the project focuses mainly on sales, profit, order status, payment, fulfilment and geographical performance.
