# Day 05 — Aggregations (`GROUP BY`, `HAVING`) & String/Date Functions

> **Goal:** Turn thousands of individual rows into clean summary reports (totals, averages, counts per group) using `GROUP BY` and `HAVING`, and master everyday String & Date functions.

---

## 1. How `GROUP BY` Works (Step-by-Step Visual)

Imagine `hr.Employees` has 4 rows:
| EmployeeId | FullName | Department | Salary |
| :--- | :--- | :--- | :--- |
| 1 | Alice | Engineering | 100,000 |
| 2 | Bob | Engineering | 120,000 |
| 3 | Charlie | HR | 70,000 |
| 4 | Diana | HR | `NULL` *(contractor)* |

When you run:
```sql
SELECT
    Department,
    COUNT(*)      AS TotalRows,
    COUNT(Salary) AS EmployeesWithSalary,
    SUM(Salary)   AS TotalPayroll,
    AVG(Salary)   AS AvgSalary
FROM hr.Employees
GROUP BY Department;
```

SQL Server puts `Engineering` rows in Bucket 1 and `HR` rows in Bucket 2, then calculates one summary row per bucket:

| Department | TotalRows | EmployeesWithSalary | TotalPayroll | AvgSalary |
| :--- | :--- | :--- | :--- | :--- |
| Engineering | 2 | 2 | 220,000 | 110,000 |
| HR | 2 | **1** *(skips NULL!)* | 70,000 | **70,000** *(70,000 / 1, NOT / 2!)* |

> 💡 **Important Rule:** Every column in `SELECT` that is **not** inside an aggregate function (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`) **must** appear in `GROUP BY`!

---

## 2. `WHERE` vs. `HAVING` (Never Mix Them Up!)

* **`WHERE`** filters **individual rows *before*** they are put into buckets (fast—reduces work early!).
* **`HAVING`** filters **entire buckets *after*** `GROUP BY` has finished calculating!

```sql
SELECT
    Department,
    COUNT(*)    AS ActiveHeadCount,
    SUM(Salary) AS TotalPayroll
FROM hr.Employees
WHERE IsActive = 1                 -- Step 1: Ignore inactive employees BEFORE grouping
GROUP BY Department                -- Step 2: Group remaining employees by Department
HAVING COUNT(*) >= 2               -- Step 3: Only keep departments with 2+ active staff
ORDER BY TotalPayroll DESC;
```

### Pro Pattern: Conditional Aggregation (`SUM(CASE WHEN ... END)`)
How do you count `High Earners (>= 100k)` and `Standard Earners (< 100k)` side-by-side in **one query**?
```sql
SELECT
    Department,
    COUNT(*) AS TotalStaff,
    SUM(CASE WHEN Salary >= 100000 THEN 1 ELSE 0 END) AS HighEarners,
    SUM(CASE WHEN Salary <  100000 THEN 1 ELSE 0 END) AS StandardEarners
FROM hr.Employees
GROUP BY Department;
```
*(Think of `CASE WHEN` as an inline `IF/ELSE` that turns matching rows into `1` and non-matching rows into `0`, then `SUM()` adds them up!)*

---

## 3. Everyday String & Date Functions

### String Functions
```sql
SELECT
    -- ✅ CONCAT() safely treats NULL as '' (whereas 'Alice' + NULL returns NULL!)
    CONCAT(FirstName, ' ', LastName) AS FullName,
    COALESCE(Phone, Email, 'No Contact') AS BestContact, -- Picks first non-NULL value
    UPPER(LEFT(DepartmentCode, 3)) AS ShortCode
FROM hr.Employees;

-- ✅ STRING_AGG (SQL 2017+): Combines multiple rows into one comma-separated list!
SELECT
    Department,
    STRING_AGG(FullName, ', ') WITHIN GROUP (ORDER BY FullName) AS TeamMembers
FROM hr.Employees
GROUP BY Department;
```

### Date & Time Functions
```sql
SELECT
    SYSUTCDATETIME()                             AS CurrentUtcTime,
    DATEADD(DAY, 30, CAST(SYSUTCDATETIME() AS DATE)) AS ThirtyDaysFromToday,
    DATEDIFF(DAY, HireDate, SYSUTCDATETIME())    AS DaysWithCompany,
    EOMONTH(SYSUTCDATETIME())                    AS LastDayOfThisMonth;
```

---

## 4. Daily Practice Exercise
Using `sales.Orders`, write one query that shows per `CustomerId`:
1. Total number of orders
2. Total revenue from `Completed` orders only (using `SUM(CASE WHEN Status = 'Completed' THEN TotalAmount ELSE 0 END)`)
3. Only include customers with `Total Orders >= 2` (`HAVING`).
