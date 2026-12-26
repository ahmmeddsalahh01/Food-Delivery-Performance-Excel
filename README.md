# Food Delivery Performance Dashboard

## Overview
An interactive Excel dashboard that analyzes a food delivery platform across 6,000 orders, 500 customers, and 15 restaurants in 8 Egyptian cities. Built with Power Pivot, DAX, PivotTables, and slicers, it covers revenue and growth, the order funnel, delivery performance, customer insights, and restaurant and rider performance. The goal is to show where the business earns, where it loses orders and revenue, and how to improve delivery speed and customer value.

## Business Questions
1. How much revenue does the platform generate, and how does it change month to month?
2. How many orders are delivered, cancelled, or refunded, and how much revenue is lost?
3. Which cities, restaurants, and cuisine types drive the most sales?
4. How fast are orders delivered, and how many arrive within the target time?
5. Do vehicle types and riders affect delivery time?
6. Who are the customers, and how much revenue does each loyalty tier bring?
7. Which restaurants have the highest cancellation rates?

## Data
- Source: Food delivery orders dataset (fictional company)
- Currency: Egyptian pounds (EGP)
- Period: 12 months of orders (January to December)
- Scale: 6,000 orders, 500 customers, 15 restaurants, 8 cities
- Cities: Alexandria, Aswan, Cairo, Giza, Luxor, Mansoura, Suez, Tanta
- Order statuses: Delivered, Cancelled, Refunded
- Payment methods: Credit Card, Cash on Delivery, Mobile Wallet
- Loyalty tiers: Bronze, Silver, Gold, Platinum
- Vehicle types: Bicycle, Car, Motorbike
- Data model: a Power Pivot star schema with a fact table (fact_orders) connected to the dimension tables dim_customer, dim_restaurant, dim_rider, and Calendar
- Analytics Engine sheet: 33 PivotTables that feed all dashboard charts and cards, controlled by slicers for month, restaurant, rider, and customer
- DAX measures: Total Orders, Total Sales, Total Sales of Delivered Orders, Total Delivered Orders, Total Cancelled Orders, Total Refunded Orders, Total Amount of Refunds, Cancellation Rate, Refund Rate, AVG Delivery Time, % of Orders Delivered Within a Target Time, Average Order Value, Number of Customers, Orders Per Customer, and Average Rider Rating

## Dashboard Pages

### 1. Revenue and Growth
KPI cards for Total Orders, Total Sales of Delivered Orders, and Average Order Value, plus revenue by payment method, sales by month, sales by cuisine type, and sales by city, with a Month slicer.

![Revenue and Growth](images/Revenue_&_Growth_Page.png)

### 2. Order Funnel
Delivered, cancelled, and refunded orders, total refunds, refund rate, order status breakdown, and cancellation rate by city and by restaurant, with a Month slicer.

![Order Funnel](images/Order_Funnel_Page.png)

### 3. Delivery Performance
Average delivery time, the percentage of orders delivered within the target time, total delivered orders, and average delivery time by vehicle type and by rider, with slicers for month, restaurant, and rider.

![Delivery Performance](images/Delivery_Performance_Page.png)

### 4. Customer Insights
Number of customers, total orders, orders per customer, total sales, and revenue by loyalty tier, with a customer name slicer.

![Customer Insights](images/Customer_Insights_Page.png)

### 5. Restaurant and Rider Performance
Average delivery time, average rider rating, total orders, restaurant performance, and cancellation rate per restaurant, with restaurant and rider slicers.

![Restaurant and Rider Performance](images/Restaurant_&_Rider_Performance_Page.png)

## Key Findings

### Overall performance
- The platform handled 6,000 orders from 500 customers (12 orders each) with 2,420,695 EGP in total sales. Delivered orders generated 2,132,701 EGP from 5,270 deliveries, an average of about 405 EGP per delivered order.
- About 287,994 EGP (11.9% of total sales) never became revenue because of cancelled and refunded orders.

### Revenue and growth
- Monthly sales stay in a narrow range of about 158K to 188K EGP. February is the weakest month and October the strongest, a gap of about 19%, with April, July, and December also strong at about 185K to 186K.
- Revenue is split almost evenly across payment methods: Credit Card (714,192 EGP), Cash on Delivery (709,983 EGP), and Mobile Wallet (708,526 EGP). Each brings in about one third, and the gap between first and last is under 1%.
- Italian (20.56%) and Asian (19.07%) cuisines lead and together account for about 40% of sales. Desserts (13.57%), Egyptian (13.34%), and Seafood (12.83%) follow, while Healthy (7.09%), Fast Food (6.96%), and Grill (6.58%) are the smallest.
- Sales by city are uneven. Aswan is the clear leader at about 430K EGP, around 20% of delivered sales, while Cairo (about 140K) and Giza (about 155K) are the lowest. The remaining cities (Alexandria, Luxor, Mansoura, Suez, and Tanta) each earn about 270K to 290K.

### Order funnel
- 87.83% of orders are delivered (5,270), 7.95% are cancelled (477), and 4.22% are refunded (253).
- Refunds cost 102,424 EGP, about 4.8% of delivered sales.
- Cancellation rates differ widely by restaurant, from 5.84% at Wok This Way up to 9.86% at Green Bowl, which is 1.7 times higher. The next highest are Pasta Nova (9.19%), Burger Hub (9.14%), and Sweet Tooth (8.98%), while Cake Studio (6.00%) and Falafel Time (6.37%) are among the lowest.
- Cancellation rates by city range from 6.00% in Cairo to 8.58% in Suez, about 43% higher, with Alexandria (8.44%) and Mansoura (8.21%) also above average.

### Delivery performance
- The average delivery time is about 35 minutes, and only 55.53% of orders arrive within the target time. That means about 44% of deliveries, roughly 2,340 orders, are late.
- Vehicle type makes no difference. Bicycles, cars, and motorbikes all average 35 minutes, so delays likely come from preparation and dispatch, not from transport.
- Average delivery time ranges from about 31 to 39 minutes between riders, and the average rider rating is 4.5.

### Customers
- Customers are loyal and active, with 12 orders each and about 4.8K EGP in spend per customer.
- Revenue is concentrated in the lowest tier. Bronze brings 48% of revenue and Silver 28%, while Gold (19%) and Platinum (5%) together bring only 24%.

## Recommendations
1. Make on-time delivery the top operational priority. With only 55.53% of orders on time, set a clear target per city, track on-time rate per restaurant and rider, and use dynamic dispatch and order batching to cut delays. Since vehicle type does not affect speed, audit restaurant preparation time and dispatch time first.
2. Reduce cancellations at the weakest restaurants. Green Bowl, Pasta Nova, Burger Hub, and Sweet Tooth cancel 9% to 10% of orders. Sync menu availability in real time, monitor preparation time, and tie partner incentives to cancellation targets, using Wok This Way and Cake Studio as benchmarks.
3. Fix cancellations in the highest-risk cities. Suez (8.58%), Alexandria (8.44%), and Mansoura (8.21%) cancel more than Cairo (6.00%). Review rider capacity and restaurant coverage in those cities and replicate Cairo's operating practices.
4. Cut refunds and recover lost sales. Refunds cost 102,424 EGP and 11.9% of total sales never turns into revenue. Analyze refund reasons by restaurant, improve packaging and quality checks, and send win-back offers to customers with cancelled orders.
5. Grow Cairo and Giza. They earn about 140K and 155K EGP against about 430K in Aswan. Study why Aswan performs so well, then expand restaurant partnerships and targeted promotions in the two weaker cities.
6. Rebalance the cuisine mix. Italian and Asian bring about 40% of sales, while Healthy, Fast Food, and Grill each bring about 7%. Add partner restaurants and run promotions in the smaller cuisines, and expand the leading ones in cities where they are underrepresented.
7. Build a loyalty upgrade path. Bronze customers produce 48% of revenue while Platinum produces only 5%. Offer tier benefits, spend-based milestones, and targeted offers that move Bronze and Silver customers up, and track revenue per customer by tier.
8. Plan for seasonality. Run campaigns and discounts in February, when sales fall about 19% below October, and increase rider capacity in peak months.
9. Encourage digital payments. All three payment methods perform equally, so offer small incentives for Mobile Wallet and Credit Card to reduce cash-handling effort and speed up refunds.
10. Introduce rider performance management. Delivery times vary from 31 to 39 minutes across riders, so reward the fastest and best-rated riders, coach those at the slow end, and add a rider ranking by rating and delivery time to the dashboard.

## Tools Used
- Microsoft Excel (PivotTables, PivotCharts, slicers, dashboard design)
- Power Pivot (data model and relationships)
- DAX (measures)
- Power Query (data cleaning and transformation)
