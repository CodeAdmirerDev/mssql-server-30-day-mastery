# Day 05 — Aggregations (`GROUP BY`, `HAVING`) & String/Date Functions

> **Goal:** Learn **how to turn raw transaction rows into executive summaries** using `GROUP BY` and `HAVING`, and master the everyday String & Date functions every SQL developer uses daily.

---

## 1. What Is `GROUP BY` & Why Is It Required?

### What Is It?
`GROUP BY` groups rows that share the same value (like `Department`) into **buckets**, and runs a summary function (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) on each bucket to return **1 summary row per group**.

### Why Is It Useful?
Instead of scrolling through 50,000 `Employee` rows to calculate payroll, `GROUP BY` lets SQL Server compute total headcount, total salary, and average salary per department in milliseconds!

### Visual Example
Suppose `hr.Employees` has 4 rows:
| EmployeeId | FullName | Department | Salary |
| :--- | :--- | :--- | :--- |
| 1 | Alice | Engineering | 100,000 |
| 2 | Bob | Engineering | 120,000 |
| 3 | Charlie | HR | 70,000 |
| 4 | Diana | HR | `NULL` *(intern)* |

```sql
SELECT
    Department,
    COUNT(*)      AS TotalRows,           -- Counts ALL rows (even NULLs)
    COUNT(Salary) AS PaidEmployees,       -- Counts ONLY non-NULL Salaries
    SUM(Salary)   AS TotalPayroll,
    AVG(Salary)   AS AvgSalary
FROM hr.Employees
GROUP BY Department;
```

**Output:**
| Department | TotalRows | PaidEmployees | TotalPayroll | AvgSalary |
| :--- | :--- | :--- | :--- | :--- |
| Engineering | 2 | 2 | 220,000 | 110,000 |
| HR | 2 | **1** *(skips Diana's NULL!)* | 70,000 | **70,000** *(70,000 / 1, NOT / 2!)* |

> ⚠️ **Golden Rule of `GROUP BY`:** Every column in your `SELECT` list that is **not** wrapped inside `SUM/COUNT/AVG/MIN/MAX` **must** appear in `GROUP BY`!

---

## 2. `WHERE` vs. `HAVING` (What Is the Difference?)

Beginners often ask: *"If both `WHERE` and `HAVING` filter data, why do we have two keywords?"*
* **`WHERE`** filters **individual rows *before*** they go into `GROUP BY` buckets. (Faster!)
* **`HAVING`** filters **entire buckets *after*** `GROUP BY` has finished calculating!

```sql
SELECT
    Department,
    COUNT(*)    AS ActiveHeadCount,
    SUM(Salary) AS TotalPayroll
FROM hr.Employees
WHERE IsActive = 1                 -- Step 1: Exclude inactive employees BEFORE grouping
GROUP BY Department                -- Step 2: Create buckets per Department
HAVING COUNT(*) >= 2               -- Step 3: Keep only buckets with 2+ active staff
ORDER BY TotalPayroll DESC;
```

---

## 3. Conditional Aggregation (`SUM(CASE WHEN ... END)`)

### What Is It & Why Is It Useful?
What if your manager wants **High Earners (>= 100k)** and **Standard Earners (< 100k)** as two separate columns side-by-side in **one** query?  
`CASE WHEN` works like an inline `IF / ELSE` inside `SUM()`:
```sql
SELECT
    Department,
    COUNT(*) AS TotalStaff,
    SUM(CASE WHEN Salary >= 100000 THEN 1 ELSE 0 END) AS HighEarners,
    SUM(CASE WHEN Salary <  100000 THEN 1 ELSE 0 END) AS StandardEarners
FROM hr.Employees
GROUP BY Department;
```

---

## 4. Essential String & Date Functions

### String Functions (Fixing `NULL` Concatenation!)
* **Why `CONCAT()` beats `+`:** In SQL Server, `'Alice' + NULL` equals **`NULL`**! `CONCAT('Alice', ' ', NULL)` safely treats `NULL` as empty text and returns `'Alice '`.
* **`COALESCE(a, b, 'Default')`:** Returns the **first non-`NULL`** value in the list.
* **`STRING_AGG(Col, ', ')` (SQL 2017+):** Combines multiple rows into one clean comma-separated string (`"Alice, Bob"`).

```sql
SELECT
    Department,
    STRING_AGG(FullName, ', ') WITHIN GROUP (ORDER BY FullName) AS TeamMembers
FROM hr.Employees
GROUP BY Department;
```

### Date Functions (Always Use UTC for Servers!)
```sql
SELECT
    SYSUTCDATETIME()                                 AS UtcNow,
    DATEADD(DAY, 30, CAST(SYSUTCDATETIME() AS DATE)) AS Plus30Days,
    DATEDIFF(DAY, HireDate, SYSUTCDATETIME())        AS DaysWithCompany,
    EOMONTH(SYSUTCDATETIME())                        AS LastDayOfMonth;
```

---

## 5. Daily Practice Exercise
Using `sales.Orders`, write one query showing per `CustomerId`:
1. Total order count (`COUNT(*)`)
2. Total `Completed` revenue (`SUM(CASE WHEN Status = 'Completed' THEN TotalAmount ELSE 0 END)`)
3. Filter to only customers with `TotalOrders >= 2` using `HAVING`.
