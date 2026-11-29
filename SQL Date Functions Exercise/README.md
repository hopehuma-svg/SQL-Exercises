
SQL Date Functions Exercise


Overview

This repository contains my completed solutions for the BrightLearn AI & Data Skills – SQL Date Functions Exercise. The worksheet covers 20 practical business scenarios plus a bonus customer segmentation challenge, demonstrating how to extract, convert, format, filter, and calculate date values across relational tables.

SQL Concepts & Functions Applied

• Date Part Extraction: DAYNAME(), MONTHNAME(), MONTH(), YEAR(), DAY(), and QUARTER().
• Current Date & Intervals: CURRENT_DATE(), DATEDIFF(), and DATEADD() for calculating elapsed days, customer age, and expected delivery windows.
• Type Conversion & Formatting: TO_DATE() and TO_CHAR() for parsing date strings and formatting display outputs.
• Period Boundaries: LAST_DAY() and DATE_TRUNC() for identifying month-end and month-start dates.
• Conditional Logic & Filtering: WHERE clauses and CASE statements for date-based filtering, weekend/weekday classification, and RFM recency segmentation.

Repository Contents

• SQL_Date_Functions_Exercise.sql / .pdf — Complete SQL queries and expected output tables for Questions 1–20 and the Bonus Challenge.
• README.md — Exercise overview and summary of queries.

Summary of Questions Covered

• Section 01 – Extract Date Parts (Q1–Q5): Extracting day names (orders), month names (customer_signups), month numbers (sales), years (transactions), and day of month (deliveries).
• Section 02 – Current Date, Convert & Format (Q6–Q10): Appending CURRENT_DATE() (employees), casting text strings to dates (online_orders), formatting dates as text (payment_dates), calculating days since last purchase (customer_purchases), and adding 7-day shipping lead times (shipping_orders).
• Section 03 – Multi-Extract & Date Filtering (Q11–Q15): Multi-column year/month/day extraction (bookings), filtering 2026 orders (yearly_orders), filtering March orders (monthly_orders), finding month-end dates (subscriptions), and finding month-start dates (campaign_sends).
• Section 04 – Advanced Date Work (Q16–Q20): Formatting month-year labels (invoice_dates), calculating customer age in years (customer_birthdays), classifying weekend vs. weekday orders (weekend_orders), extracting quarters (quarterly_transactions), and filtering orders older than 30 days (recent_orders).
• Section 05 – Bonus Challenge: Customer recency segmentation (customer_recency) classifying customers as Active (<= 30 days), At Risk (31–90 days), or Inactive (> 90 days).

Author

Elizabeth Huma
Postgraduate Diploma in Business Intelligence | BCom Honours in Business Management
