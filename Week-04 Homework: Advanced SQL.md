# Advanced SQL Homework

**Database:** PostgreSQL 16 (same `workshop` schema from class)
**Submission:** Submit a single `.sql` file with all your answers. Each answer should be preceded by a comment like `-- Q1`, `-- Q2`, etc.

---

## Setup

Use the same Docker + DBeaver environment and workshop schema from the class session. All questions below work on the existing tables: `customers`, `orders`, `order_items`, `products`, `employees`, `sales_data`, `user_events`, `students`.

---

## Part 1: Joins & Set Operations (3 questions)

### Q1 — Employees with No Direct Reports

Using a `LEFT JOIN`, find all employees who have **no one reporting to them** (i.e., no other employee has them as `manager_id`). Show `emp_id`, `name`, `department`, and `salary`.

### Q2 — Employee Salary vs Manager Salary

Using a self join, list each employee alongside their manager's name and salary. Add a column `earns_more_than_manager` that is `TRUE` if the employee's salary exceeds their manager's salary, `FALSE` otherwise. Exclude top-level managers (those with no manager).

### Q3 — Customers Who Ordered in Both January and February

Using `INTERSECT`, find the `customer_id` and full name of customers who placed at least one order in **both** January 2026 and February 2026.

---

## Part 2: Window Functions (4 questions)

### Q4 — Top 2 Most Expensive Orders per Customer

Using `DENSE_RANK()` with `PARTITION BY`, find the top 2 most expensive orders for each customer. Show `customer name`, `order_id`, `total_amount`, and the rank. Only include customers who have at least 2 orders.

### Q5 — Month-over-Month Revenue Change

Calculate the total monthly revenue from orders, then use `LAG()` to show:
- `order_month`
- `monthly_revenue`
- `prev_month_revenue`
- `revenue_change_pct` (percentage change from previous month, rounded to 1 decimal)

### Q6 — Running Total of Orders per Customer

For each customer, show every order with a **cumulative (running) total** of `total_amount` ordered by `order_date`. Use a window function with `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Include `customer name`, `order_date`, `total_amount`, and `running_total`.

### Q7 — Salary Percentile per Department

For each employee, calculate their `PERCENT_RANK()` **within their department** (not company-wide). Show `name`, `department`, `salary`, and `dept_pct_rank` rounded to 3 decimal places.

---

## Part 3: CTEs & Subqueries (3 questions)

### Q8 — Customer Tier Report with Order Details

Using chained CTEs:
1. First CTE: calculate each customer's `total_spent` and `order_count`
2. Second CTE: assign a tier (`'VIP'` if total_spent >= 1000, `'Regular'` if >= 200, else `'Low-Value'`)
3. Final query: show the tier distribution — how many customers are in each tier, and what is the average spending per tier

### Q9 — Recursive Number Series

Using a recursive CTE, generate a series of numbers from 1 to 10 along with their **factorial** values. Output columns: `n`, `factorial`.

*Hint: The anchor is `n=1, factorial=1`. The recursive step multiplies the previous factorial by `n+1`.*

### Q10 — Orders Above Customer Average

Using a **correlated subquery**, find all orders where the `total_amount` is greater than the **average order amount for that customer**. Show `customer name`, `order_id`, `total_amount`, and `customer_avg`.

---

## Part 4: Data Cleaning (2 questions)

### Q11 — Deduplication with DISTINCT ON

Create a temporary table called `raw_events` by duplicating `user_events` (insert all rows twice). Then write a query using PostgreSQL's `DISTINCT ON` to deduplicate the table, keeping the **earliest** occurrence of each `(user_id, event_type, event_time)` combination.

### Q12 — NULL Handling Report

Write a single query that produces a summary of NULL values across the `customers` table. For each column that can contain NULLs (`phone`, `city`), show:
- `column_name`
- `null_count`
- `total_rows`
- `null_percentage` (rounded to 1 decimal)

*Hint: Use `UNION ALL` to combine results for each column, or use a cross-tab approach.*

---

## Part 5: Analytical Patterns (3 questions)

### Q13 — Pivot: Monthly Order Count by Status

Create a pivot table showing order counts by month (rows) and status (columns). Columns should be: `month`, `completed`, `shipped`, `pending`, `cancelled`, `total`. Use `CASE` expressions inside `COUNT` or the `FILTER` clause.

### Q14 — Category Revenue Contribution with Cumulative %

Show each product category's revenue, its percentage of total revenue, and a **cumulative percentage** (running total of percentages ordered by revenue descending). This tells us which categories make up 80% of revenue (Pareto analysis).

Output: `category`, `total_revenue`, `pct_contribution`, `cumulative_pct`

### Q15 — Session Duration Analysis

Using the sessionization pattern from class (30-minute gap = new session), calculate for each user:
- `user_id`
- `total_sessions`
- `avg_session_duration_minutes` (average time between first and last event in a session, rounded to 1 decimal)
- `avg_events_per_session`

---

## Part 6: Performance & Patterns (2 questions)

### Q16 — Date Spine with Running Average

Generate a date spine for the full month of February 2026. For each day, show:
- `report_date`
- `daily_revenue` (0 if no orders)
- `rolling_avg_7d` (7-day rolling average of daily revenue)

### Q17 — ROLLUP Summary Report

Using `ROLLUP`, produce a report of total revenue by `city` and `product category` that includes:
- Revenue per city + category combination
- Subtotal per city
- Grand total

Use `COALESCE` to replace NULL group labels with `'** TOTAL **'`.

---

## Bonus Challenge

### Q18 — Complete Customer 360 View

Write a single query (using CTEs) that produces a comprehensive customer profile with the following columns:

| Column | Description |
|--------|-------------|
| `full_name` | First + last name |
| `city` | Customer city |
| `days_since_signup` | Days between signup_date and `'2026-03-15'` |
| `total_orders` | Number of orders |
| `total_spent` | Sum of order amounts |
| `avg_order_value` | Average order amount |
| `favorite_category` | The category they spent the most on |
| `days_since_last_order` | Days since their most recent order (relative to `'2026-03-15'`) |
| `customer_tier` | VIP / Regular / Low-Value (same thresholds as Q8) |
| `spending_rank` | Their rank by total_spent across all customers |

Order the result by `total_spent DESC`.

---

**Good luck!**
