# Quickbite_SQL
SQL analysis of QuickBite, a food delivery platform, using a star schema. Answers 15 business questions on revenue, restaurants, customers and delivery performance, and runs 6 data quality checks to catch duplicate accounts, unusually large bills, late deliveries, suspicious agent activity and orders dated before sign-up.

# QuickBite – Food Delivery SQL Analysis

## About the Project
QuickBite is a food delivery platform operating in major Indian cities. In this project, I used SQL to study its orders, customers, restaurants and delivery agents, and to find problems in the data.

## Database Design (Star Schema)

| Table | What it stores |
|---|---|
| FACT_ORDERS | Every order: amount, date, delivery time, rating, payment mode |
| DIM_CUSTOMER | Customer details and joining date |
| DIM_RESTAURANT | Restaurant name, city, cuisine, rating |
| DIM_DELIVERY_AGENT | Agent name, city, vehicle, rating |

## Business Questions (Q1–Q15)
- **Revenue:** orders and revenue by city and year, payment mode share
- **Restaurants:** top restaurants and cuisines, peak order value, revenue growth
- **Customers:** top spenders, loyal customers, yearly order trends
- **Delivery:** agent performance, delivery time by city, fleet capacity

## Data Anomaly Checks (Q16–Q21)
- Duplicate customer accounts
- Agents with more than 50 orders in one day
- Orders above 3 times the average amount
- Deliveries taking more than 180 minutes
- Orders dated before the customer joined
- Orders linked to duplicate accounts

## Files
- `DIM_CUSTOMER.csv` - Stores customer profile information
- `DIM_DELIVERY_AGENT.csv` - Stores delivery agent profile information
- `DIM_RESTAURANT.csv` - Stores details of all partner restaurants
- `FACT_ORDERS.csv` - Central fact table recording every delivery transaction
- `QuickBite_Project.pdf` - Documentation of QuickBite Project
- `Quickbite Project Solutions.sql` – SQL queries for all 21 questions

## Skills Used
SQL, joins, aggregations, subqueries, CTEs, window functions, data quality checks
