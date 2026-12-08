# Day 03 — `SELECT`, Filtering, Sorting, `TOP`, `DISTINCT` & `NULL` Traps

> **Goal:** Master the **logical execution order** of a SQL query and avoid the most common `NULL` and `SELECT *` bugs.

---

## 1. Logical Query Processing Order (Crucial!)

You *write* `SELECT` first, but SQL Server **executes** clauses in this exact order:
```text
1. FROM / JOIN   (Get & combine tables)
2. WHERE         (Filter individual rows — CANNOT use SELECT aliases here!)
3. GROUP BY      (Group rows)
4. HAVING        (Filter groups)
5. SELECT        (Compute expressions & aliases)
6. DISTINCT      (Remove duplicate rows)
7. ORDER BY      (Sort — CAN use SELECT aliases here!)
8. TOP / OFFSET  (Limit output rows)
```
*(That's why `WHERE Total > 100` fails if `Total` is an alias defined in `SELECT`!)*

---

## 2. Core Filtering & Sorting

```sql
-- ❌ BAD: SELECT * pulls unnecessary columns and breaks Covering Indexes
SELECT * FROM hr.Employees;

-- ✅ GOOD: Always list explicit columns
SELECT TOP (10)
    EmployeeId,
    FullName,
    Salary,
    HireDate
FROM hr.Employees
WHERE IsActive = 1
  AND Salary BETWEEN 50000 AND 150000
  AND DepartmentId IN (1, 2, 3)
  AND FullName LIKE N'A%'
ORDER BY Salary DESC, EmployeeId ASC; -- Tie-breaker guarantees deterministic order!
```

---

## 3. The `NULL` Trap (3-Valued Logic: `TRUE`, `FALSE`, `UNKNOWN`)

In SQL, `NULL` means **"Unknown"**—not `0` or `""`.
* `NULL = NULL` evaluates to **`UNKNOWN` (falsy)**, NOT `TRUE`!
* `NULL <> 'Active'` ALSO evaluates to **`UNKNOWN`**!

```sql
-- ❌ BUG: Never returns rows where ManagerId is NULL!
SELECT FullName FROM hr.Employees WHERE ManagerId = NULL;

-- ✅ CORRECT: Always use IS NULL / IS NOT NULL
SELECT FullName FROM hr.Employees WHERE ManagerId IS NULL;

-- ❌ BUG: Drops rows where Status is NULL!
SELECT OrderId FROM sales.Orders WHERE Status <> 'Cancelled';

-- ✅ CORRECT: Handle NULL explicitly (or use IS DISTINCT FROM in SQL 2022+)
SELECT OrderId FROM sales.Orders WHERE Status <> 'Cancelled' OR Status IS NULL;
```

---

## 4. Daily Practice Exercise
Insert 5 sample employees (including 1 with `ManagerId = NULL`) and practice writing queries using `IS NULL`, `BETWEEN`, `LIKE`, and `ORDER BY ... DESC` with `TOP (3)`.
