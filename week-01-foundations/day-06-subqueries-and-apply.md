# Day 06 — Subqueries, `EXISTS` vs. `IN` & `CROSS / OUTER APPLY`

> **Goal:** Learn how to nest a query inside another query safely—avoiding the infamous `NOT IN` + `NULL` trap—and solve "Top N per group" cleanly using `CROSS APPLY` / `OUTER APPLY`.

---

## 1. What Is a Subquery?
A **Subquery** is simply a `SELECT` query nested inside another query (inside `WHERE`, `FROM`, or `SELECT`).

```sql
-- Example: Find employees earning MORE than the company average salary
SELECT FullName, Salary
FROM hr.Employees
WHERE Salary > (
    SELECT AVG(Salary) FROM hr.Employees
);
```
*(SQL Server calculates `(SELECT AVG(Salary) ...)` first—say `85,000`—and then runs `WHERE Salary > 85000`.)*

---

## 2. `EXISTS` vs. `IN` (and the Dangerous `NOT IN` + `NULL` Trap!)

Suppose you want to find **Departments that currently have ZERO employees**.

### ❌ Why `NOT IN` Fails Silently When `NULL` Exists
If even **one** employee has `DepartmentId = NULL`:
```sql
-- ❌ BUG: Returns ZERO rows!
SELECT DepartmentId, DepartmentName
FROM hr.Departments
WHERE DepartmentId NOT IN (SELECT DepartmentId FROM hr.Employees);
```
**Why?** Under the hood, `DepartmentId NOT IN (1, 2, NULL)` expands to:  
`DepartmentId <> 1 AND DepartmentId <> 2 AND DepartmentId <> NULL`  
Because `anything <> NULL` is `UNKNOWN`, the whole `AND` chain becomes `UNKNOWN`—and **nothing is returned**!

### ✅ Always Use `NOT EXISTS` Instead!
```sql
-- ✅ SAFE & FAST: Ignores NULLs and stops searching as soon as 1 match is found!
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
WHERE NOT EXISTS (
    SELECT 1
    FROM hr.Employees AS e
    WHERE e.DepartmentId = d.DepartmentId
);
```
*Note: `SELECT 1` doesn't actually return the number 1—it's just a convention meaning "I only care if at least one row exists."*

---

## 3. `CROSS APPLY` & `OUTER APPLY` (Top N Per Group)

Imagine your manager asks:  
*"Give me every Customer, along with their **2 most recent Orders**."*

A normal `JOIN` returns **all** orders, and `TOP (2)` on the outer query would only return 2 rows total—not 2 **per customer**!  
**`APPLY`** solves this by running a small subquery **for each row** of the outer table:

* **`CROSS APPLY`** = Like `INNER JOIN` (hides customers with 0 orders).
* **`OUTER APPLY`** = Like `LEFT JOIN` (keeps customers with 0 orders, showing `NULL`s).

```sql
SELECT
    c.CustomerId,
    c.FullName,
    recent.OrderId,
    recent.OrderDate,
    recent.TotalAmount
FROM sales.Customers AS c
OUTER APPLY (
    SELECT TOP (2)
        o.OrderId,
        o.OrderDate,
        o.TotalAmount
    FROM sales.Orders AS o
    WHERE o.CustomerId = c.CustomerId
    ORDER BY o.OrderDate DESC, o.OrderId DESC
) AS recent;
```

---

## 4. Daily Practice Exercise
1. Write a query using `EXISTS` to find all Customers who have placed at least one `Completed` order over `1,000`.
2. Write a query using `OUTER APPLY` to show every Department and its **single highest-paid employee**.
