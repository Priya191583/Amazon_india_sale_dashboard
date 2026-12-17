# Amazon India Sales Dashboard

Tool used: Excel

## 1. Project overview
An Excel dashboard for the Amazon India seller team that shows sales and profit
performance, what drives it, and where revenue is lost to cancelled and returned
orders.

## 2. Dataset
10,000 rows × 13 columns, orders from 01-Jan-2024 to 30-Aug-2026. The dashboard
covers: overall performance with monthly trend, categories and top products,
order status with return/cancellation rates, and payment, fulfilment and state
performance.

## 3. Data preparation
- Checks done: no missing values, no duplicate rows, no duplicate Order_IDs;
  Order_Date confirmed as a date type and checked against the original file.
- Fields I created: Month_Year, Net_Sales.
- Cancelled and returned orders (9.85% of orders): they carry ₹0 profit but
  stay in Total Sales, so gross sales are overstated by ₹1.56 Cr (10.04%).
  I report Total Sales as gross and show Net Sales (₹14.01 Cr) separately.

## 4. KPI definitions
- Total Sales = SUM(Total_Sales_INR) = ₹15.58 Cr
- Total Profit = SUM(Profit_INR) = ₹3.32 Cr
- Profit Margin % = Total Profit ÷ Total Sales = 21.29%
- Average Order Value = Total Sales ÷ Total Orders = ₹15,579
- Return Rate % = Returned orders ÷ Total orders = 4.85%
- Cancellation Rate % = Cancelled orders ÷ Total orders = 5.00%

## 5. Key findings
1. Electronics & Mobiles gives 79.0% of sales (₹12.36 Cr) from 30.5% of orders,
   while Pantry & Groceries gives only 1.0%.
2. Every category earns about 21–22% margin, so profit follows sales volume;
   no category is more profitable per rupee.
3. Cancelled + returned orders are 9.85% of orders and ₹1.56 Cr of sales, with
   zero profit. Only 81.47% of orders are delivered.
4. UPI brings 50.4% of sales and COD 14.8%. Net Banking has the highest return
   rate (6.05%).
5. Amazon FBA handles 69% of sales. Seller Flex has the highest cancellation
   rate (6.31%) and Merchant (FBM) the highest return rate (5.31%).
6. Maharashtra (19%), Karnataka (16%) and Delhi (14%) make up 49% of sales.
   Average monthly sales in 2026 (₹5.15 Cr) are about 8.6% above 2025 (₹4.74 Cr).

## 6. Recommendations
1. Protect and grow Electronics & Mobiles (finding 1), and test bundles to lift
   the low-sales categories.
2. Cut cancellations and returns on Seller Flex and FBM (finding 5), for example
   with better delivery checks and clearer product pages. Each 1 point of
   cancellation/returns recovered is about ₹16 lakh of sales.
3. Prioritise stock and ads in the top three states (finding 6) and review why
   smaller states lag.

## 7. How to use the dashboard
Slicers for Category, Payment Method and Order Status filter every chart and KPI card together. Clear a filter with the
funnel icon.

## 8. Limitations
No cost, customer or marketing-spend data; shipped orders (8.68%) are not yet
final; profit is as provided and cannot be broken into cost components.
