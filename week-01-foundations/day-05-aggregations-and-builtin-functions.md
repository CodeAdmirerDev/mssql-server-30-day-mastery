# Day 05 — Aggregations (`GROUP BY`, `HAVING`) & String/Date Functions

> **Goal:** Summarize millions of rows into actionable metrics using `GROUP BY`, `HAVING`, `ROLLUP`, and master modern T-SQL String & Date functions.

---

## 1. `WHERE` vs. `HAVING` (Know the Difference!)

* **`WHERE`** filters **individual rows *before*** grouping (faster—reduces rows early!).
* **`HAVING`** filters **aggregated groups *after*** `GROUP BY` (e.g., `HAVING COUNT(*) > 5`).

```sql
SELECT
    d.DepartmentName,
    COUNT(e.EmployeeId) AS HeadCount,
    SUM(e.Salary)       AS TotalPayroll,
    AVG(e.Salary)       AS AvgSalary
FROM hr.Departments AS d
JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.IsActive = 1               -- Filter rows BEFORE grouping
GROUP BY d.DepartmentName
HAVING COUNT(e.EmployeeId) >= 3    -- Filter groups AFTER grouping
ORDER BY TotalPayroll DESC;
```

### `COUNT(*)` vs. `COUNT(ColumnName)`
* `COUNT(*)` counts **all rows** (including `NULL`s).
* `COUNT(ManagerId)` counts **only non-`NULL`** values!

### Conditional Aggregation (`SUM(CASE WHEN ... END)`)
Compute multiple filtered counts in **one single scan**:
```sql
SELECT
    DepartmentId,
    COUNT(*) AS TotalEmployees,
    SUM(CASE WHEN Salary >= 100000 THEN 1 ELSE 0 END) AS SeniorCount,
    SUM(CASE WHEN Salary <  100000 THEN 1 ELSE 0 END) AS JuniorCount
FROM hr.Employees
GROUP BY DepartmentId;
```

---

## 2. Essential String & Date Functions

```sql
-- Modern String Aggregation (SQL 2017+)
SELECT DepartmentId, STRING_AGG(FullName, ', ') WITHIN GROUP (ORDER BY FullName) AS Members
FROM hr.Employees
GROUP BY DepartmentId;

-- Safe String & Null helpers
SELECT
    CONCAT(FirstName, ' ', LastName) AS FullName, -- CONCAT ignores NULLs cleanly (unlike +)
    COALESCE(Phone, Email, 'N/A')    AS Contact,
    UPPER(LEFT(DepartmentCode, 3))   AS ShortCode
FROM hr.Employees;

-- Modern Date Math (Always use SYSUTCDATETIME() for UTC!)
SELECT
    SYSUTCDATETIME()                             AS UtcNow,
    DATEADD(DAY, 30, CAST(SYSUTCDATETIME() AS DATE)) AS Plus30Days,
    DATEDIFF(DAY, HireDate, SYSUTCDATETIME())    AS DaysEmployed,
    EOMONTH(SYSUTCDATETIME())                    AS EndOfCurrentMonth;
```

---

## 3. Daily Practice Exercise
Write a single query against `sales.Orders` that returns each `CustomerId`'s total order count, total revenue, and separate counts for `Completed` vs. `Cancelled` orders using `SUM(CASE WHEN ...)`.
