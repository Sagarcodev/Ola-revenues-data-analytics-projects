# Ola Ride Booking Data Analytics (SQL & Power BI)

## Project Overview

This project analyzes **100,000+ Ola ride booking records** using **Microsoft SQL Server** and **Microsoft Power BI** to uncover valuable business insights related to booking performance, revenue, cancellations, customer behavior, and operational efficiency.

The objective of this project is to demonstrate practical SQL querying, KPI analysis, and dashboard development skills commonly required for Data Analyst roles.

---

# Dataset

The dataset contains over **100,000 ride booking records** with information including:

- Booking ID
- Booking Date & Time
- Booking Status
- Customer ID
- Vehicle Type
- Pickup Location
- Drop Location
- Booking Value
- Ride Distance
- Payment Method
- Customer Rating
- Driver Rating
- Cancellation Details
- Incomplete Ride Information

---

# Technologies Used

## Database

- Microsoft SQL Server 2022

## Data Visualization

- Microsoft Power BI

## Other Tools

- Microsoft Excel
- Git & GitHub

---

# Key Performance Indicators (KPIs)

- Total Bookings
- Successful Bookings
- Cancelled Bookings
- Cancellation Rate
- Total Revenue
- Average Booking Value
- Average Ride Distance
- Average Driver Rating
- Average Customer Rating

---

# Business Questions

## Booking Analysis

- Total Ride Bookings
- Successful Bookings
- Cancelled Bookings
- Booking Status Distribution
- Daily Booking Trend
- Hourly Booking Trend

---

## Revenue Analysis

- Total Revenue
- Average Booking Value
- Revenue by Vehicle Type
- Revenue by Payment Method

---

## Ride Analysis

- Average Ride Distance
- Vehicle-wise Booking Distribution
- Pickup & Drop Location Analysis

---

## Customer Analysis

- Customer Rating Distribution
- Customer Cancellation Reasons
- Preferred Payment Methods

---

## Driver Analysis

- Driver Rating Distribution
- Driver Cancellation Reasons
- Incomplete Ride Analysis

---

# Dashboard Pages

### Executive Dashboard

- Total Revenue
- Total Bookings
- Successful Bookings
- Cancelled Bookings
- Average Booking Value

### Booking Dashboard

- Booking Trend
- Booking Status
- Hourly Booking Trend
- Daily Booking Trend

### Revenue Dashboard

- Revenue by Vehicle Type
- Revenue by Payment Method

### Customer Dashboard

- Customer Ratings
- Customer Cancellation Analysis

### Driver Dashboard

- Driver Ratings
- Driver Cancellation Analysis
- Incomplete Ride Analysis

---

# Key Insights

- Identified peak booking hours and busiest booking days.
- Compared successful and cancelled ride percentages.
- Evaluated revenue contribution by vehicle category.
- Analyzed customer and driver rating patterns.
- Identified major reasons behind ride cancellations.
- Examined customer payment preferences.
- Evaluated operational performance using booking KPIs.

---

# Business Recommendations

- Increase driver availability during peak booking hours.
- Reduce cancellations by analyzing customer and driver cancellation patterns.
- Improve customer satisfaction through driver performance monitoring.
- Optimize vehicle allocation based on booking demand.
- Promote preferred digital payment methods for faster transactions.
- Monitor incomplete rides to improve operational efficiency.

---

# SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- Aggregate Functions
- CASE Statements
- INNER JOIN
- LEFT JOIN
- Common Table Expressions (CTEs)
- Window Functions
- Subqueries
- DATEPART()
- FORMAT()

---

# Sample SQL Queries

## Total Bookings

```sql
SELECT COUNT(*) AS Total_Bookings
FROM ola_bookings;
```

---

## Successful Bookings

```sql
SELECT COUNT(*) AS Successful_Bookings
FROM ola_bookings
WHERE Booking_Status='Success';
```

---

## Cancelled Bookings

```sql
SELECT COUNT(*) AS Cancelled_Bookings
FROM ola_bookings
WHERE Booking_Status LIKE '%Cancelled%';
```

---

## Total Revenue

```sql
SELECT
SUM(Booking_Value) AS Total_Revenue
FROM ola_bookings;
```

---

## Revenue by Vehicle Type

```sql
SELECT
Vehicle_Type,
SUM(Booking_Value) AS Revenue
FROM ola_bookings
GROUP BY Vehicle_Type
ORDER BY Revenue DESC;
```

---

## Hourly Booking Trend

```sql
SELECT
DATEPART(HOUR, Time) AS Booking_Hour,
COUNT(*) AS Total_Bookings
FROM ola_bookings
GROUP BY DATEPART(HOUR, Time)
ORDER BY Booking_Hour;
```

---

## Average Customer Rating

```sql
SELECT
ROUND(AVG(Customer_Rating),2) AS Average_Customer_Rating
FROM ola_bookings;
```

---

# Repository Structure

```
Ola-Ride-Booking-Data-Analytics-SQL-PowerBI
│
├── Dataset
│   └── Bookings100000.csv
│
├── SQL Queries
│   ├── Ola data analytics.sql
│   └── Ola data analytics1.sql
│
├── Power BI Dashboard
│   └── Ola Data Analytics Project.pbix
│
├── Dashboard Screenshots
│   ├── Executive Dashboard.png
│   ├── Booking Dashboard.png
│   ├── Revenue Dashboard.png
│   ├── Customer Dashboard.png
│   └── Driver Dashboard.png
│
└── README.md
```

---

# Skills Demonstrated

- SQL
- Microsoft SQL Server
- Power BI
- Data Cleaning
- Data Analysis
- Dashboard Development
- KPI Reporting
- Business Intelligence
- Data Visualization
- Exploratory Data Analysis (EDA)

---

# Future Improvements

- Build interactive drill-through dashboards.
- Integrate live database connectivity.
- Add predictive analytics using Python.
- Develop booking demand forecasting models.
- Deploy dashboards using Power BI Service.

---

# Author

**Sagar Kumar**

**LinkedIn**
https://www.linkedin.com/in/sagar-singh-dqa/

**GitHub**
https://github.com/Sagarcodev
