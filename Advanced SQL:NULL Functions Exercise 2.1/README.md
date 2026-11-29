#### Advanced SQL: NULL Functions (Exercise 2.1)

#### Overview

This repository contains my completed practical worksheet for **BrightLearn Data Analytics – Exercise 2.1: Advanced SQL – NULL Functions**. The exercise demonstrates how to handle, filter, replace, and aggregate NULL values across 16 relational database tables using standard SQL functions. 

#### SQL Concepts & Functions Applied

* **COALESCE()**: Returning the first non-NULL expression in a list and assigning default fallback values (e.g., 0, 'Not Assigned', 'Pending', 'No Email', 'Unknown', 'TBD').
* **ISNULL() & IS NULL**: Filtering records with missing values (customer_id IS NULL) and counting incomplete rows (COUNT(*)).
* **Arithmetic with NULLs**: Safely calculating post-discount pricing (price - COALESCE(discount, 0)) without returning NULL totals.
* **Multi-Column Fallback Logic**: Prioritizing primary vs. secondary contact details (COALESCE(phone, alt_phone, 'No Contact')) and user preferences.

#### Repository Contents

* Exercise_2.1_SQL_NULL_Functions.pdf — Scanned handwritten SQL queries and drawn final output tables for Questions 1–20.
* README.md — Project overview and exercise summary.

#### Summary of Tables Covered (Q1 – Q20)

1. **Employees (Q1–Q2):** Default salary (0) and department assignment ('Not Assigned').
2. **Orders (Q3–Q4):** Filtering NULL customer IDs using ISNULL() and flagging pending delivery dates.
3. **Students (Q5–Q6):** Replacing ungraded entries with 0 and counting ungraded students.
4. **Products (Q7):** Calculating net final prices when discount values are NULL.
5. **Customers (Q8–Q9):** Counting missing emails and displaying 'No Email' placeholders.
6. **Payments (Q10):** Handling missing payment methods ('Unknown').
7. **Inventory (Q11):** Standardizing missing stock quantities to 0.
8. **Employees_Extra (Q12):** Returning the first available reward between bonus and commission.
9. **Classes (Q13):** Counting classes without an assigned room.
10. **Attendance (Q14):** Marking missing attendance records as 'Not Marked'.
11. **Bank_Accounts (Q15):** Defaulting missing account types and balances.
12. **Projects (Q16):** Displaying 'TBD' for unscheduled project start dates.
13. **Reviews (Q17):** Formatting missing product comments and ratings.
14. **Suppliers (Q18):** Multi-column fallback for primary and alternative phone numbers.
15. **User_Settings (Q19):** Applying default theme, language, and timezone settings.
16. **Maintenance (Q20):** Assigning default issue descriptions and technician statuses.

#### Author

**Elizabeth Huma**
