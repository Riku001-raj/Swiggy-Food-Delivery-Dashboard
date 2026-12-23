# Swiggy-Food-Delivery-Dashboard
An interactive Excel dashboard that analyses 8,000 food delivery orders (January 2024 to September 2026) by revenue, restaurants, cuisines, payment methods and ratings.
Business questions
How does revenue change by month?
Which restaurants earn the most?
Which payment methods do customers use?
Which cuisines receive the most orders?
Do higher-rated restaurants get larger orders?
Dashboard features
KPIs: Total Revenue, Total Orders, Average Order Value
Charts: Monthly revenue trend, top restaurants by revenue, orders by payment method, orders by cuisine, rating vs average order value
Slicers: City (customer), cuisine, payment method, order status
Tools and techniques

Microsoft Excel, Power Query (merging orders, customers and restaurants), PivotTables, PivotCharts and slicers

Data model
Table	Rows	Key fields
Orders	8,000	order date and time, value, discount, delivery fee, payment method, status
Customers	600	gender, age, city, signup date
Restaurants	250	name, city, cuisine, rating, cost for two

Net revenue = order value - discount + delivery fee, rounded to the rupee.

Headline numbers (no filters)
Metric	Value
Total orders	8,000
Revenue, all order statuses	₹73.0 lakh
Revenue, delivered orders only	₹48.4 lakh
Average order value (all orders)	₹912
Average delivery time	40.2 minutes
Key insights
Only 66% of orders were delivered. About 17% were cancelled and 17% returned.
Bakery (1,053 orders) and Street Food (1,013) are the most ordered cuisines.
Orders are spread fairly evenly across the six payment methods.
Restaurant rating shows almost no linear relationship with order value.
How to use
Download Swiggy-Dashboard.xlsx.
Open it in desktop Excel (2016 or later recommended).
Open the DASHBOARD sheet and use the slicers to filter.
Author

## Pranab Nandi ##
