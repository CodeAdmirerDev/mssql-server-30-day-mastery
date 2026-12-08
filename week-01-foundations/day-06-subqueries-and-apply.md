# Day 06 — Subqueries, `EXISTS` vs. `IN` & `CROSS / OUTER APPLY`

> **Goal:** Learn **what** Subqueries and `APPLY` are, **why** `NOT EXISTS` saves you from the #1 `NULL` bug (`NOT IN`), and **how** `OUTER APPLY` solves "Top N per group" cleanly.

---

## 1. What Is a Subquery?

### What Is It? (Plain English)
A **Subquery** is a query nested **inside** another query. Think of it as asking SQL Server to figure out an intermediate answer first, then use that answer in the outer query.

### Best Example
*"Find all employees who earn MORE than the company's average salary."*
```sql
-- Step 1 (Inner): Calculates AVG(Salary) = 90,000
-- Step 2 (Outer): Runs WHERE Salary > 90000
SELECT FullName, Salary
FROM hr.Employees
WHERE Salary > (
    SELECT AVG(Salary) FROM hr.Employees
);
```

---

## 2. `EXISTS` vs. `IN` (and Why `NOT IN` Is Dangerous!)

### What Is the Problem with `NOT IN`?
Suppose `Departments` has `(1, 2, 3)`, and one Employee has `DepartmentId = NULL`. You want to find **Departments with 0 employees**:

```sql
-- ❌ BUG: Returns ZERO rows if ANY employee has DepartmentId = NULL!
SELECT DepartmentId, DepartmentName
FROM hr.Departments
WHERE DepartmentId NOT IN (SELECT DepartmentId FROM hr.Employees);
```
**Why does it fail?**  
`DepartmentId NOT IN (1, 2, NULL)` translates to:  
`DepartmentId <> 1 AND DepartmentId <> 2 AND DepartmentId <> NULL`  
Because `anything <> NULL` is `UNKNOWN` (Day 03!), the entire `AND` expression becomes `UNKNOWN`—so **0 rows are returned!**

### ✅ Solution: Always Use `NOT EXISTS`!
* **What it does:** For each Department, `NOT EXISTS` checks if at least 1 matching Employee row exists.
* **Why it's better:**
  1. **100% `NULL`-safe!**
  2. **Faster (Short-circuits):** Stops scanning as soon as it finds the *very first* matching Employee.

```sql
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
WHERE NOT EXISTS (
    SELECT 1
    FROM hr.Employees AS e
    WHERE e.DepartmentId = d.DepartmentId
);
```

---

## 3. `CROSS APPLY` & `OUTER APPLY` (Top N Per Group)

### What Is `APPLY` & Why Is It Required?
Imagine your boss asks:  
*"Show me every Customer, along with their **2 most recent Orders**."*

* If you use a normal `LEFT JOIN`, you get **all** orders (not just the top 2).
* If you use `SELECT TOP (2) ...` on the outer query, you only get 2 rows total—not 2 **for each** customer!

**`APPLY`** solves this by acting like a **`for each` loop**: for every row in the Left table, it runs the Right subquery!
* **`CROSS APPLY`** = Like `INNER JOIN` (drops Left rows if the Right subquery returns 0 rows).
* **`OUTER APPLY`** = Like `LEFT JOIN` (keeps Left rows even if the Right subquery returns 0 rows, filling `NULL`s).

### Best Example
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
1. Use `EXISTS` to find Customers who have at least one `Completed` order over `1,000`.
2. Use `OUTER APPLY` to list every Department along with its **single highest-paid employee**.
