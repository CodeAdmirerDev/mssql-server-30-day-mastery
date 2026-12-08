# Day 06 — Subqueries, `EXISTS` vs. `IN` & `CROSS / OUTER APPLY`

> **Goal:** Write nested queries safely—understanding why `NOT IN` is dangerous with `NULL`s, when `EXISTS` beats `IN`, and how `CROSS APPLY` solves "Top N per group".

---

## 1. The `NOT IN` + `NULL` Trap (Classic Bug!)

Suppose `Departments` has IDs `(1, 2, 3)` and one Employee has `DepartmentId = NULL`.
```sql
-- ❌ BUG: Returns ZERO rows if ANY row in the subquery is NULL!
-- Why? "id NOT IN (1, NULL)" means "id <> 1 AND id <> NULL" -> UNKNOWN!
SELECT DepartmentId FROM hr.Departments
WHERE DepartmentId NOT IN (SELECT DepartmentId FROM hr.Employees);

-- ✅ ALWAYS USE NOT EXISTS (Null-safe AND short-circuits on first match!)
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
WHERE NOT EXISTS (
    SELECT 1
    FROM hr.Employees AS e
    WHERE e.DepartmentId = d.DepartmentId
);
```

---

## 2. `EXISTS` vs. `IN`
* **`EXISTS`:** Evaluates to `TRUE` as soon as the subquery finds **1 matching row** (short-circuits). Safe with `NULL`s and works on multi-column conditions.
* **`IN`:** Fine for small hardcoded lists (`WHERE Status IN ('New', 'Open')`), or when the subquery has no `NULL`s and is small.

---

## 3. `CROSS APPLY` & `OUTER APPLY` (Top N Per Group)

How do you get **every Department + its Top 2 highest-paid Employees**?
* A normal `JOIN` can't use `TOP (2)` per Department.
* **`OUTER APPLY`** runs a correlated subquery for each row on the left:

```sql
SELECT
    d.DepartmentName,
    topEmp.FullName,
    topEmp.Salary
FROM hr.Departments AS d
OUTER APPLY (
    SELECT TOP (2) e.FullName, e.Salary
    FROM hr.Employees AS e
    WHERE e.DepartmentId = d.DepartmentId
    ORDER BY e.Salary DESC, e.EmployeeId ASC
) AS topEmp;
```
*(Use `CROSS APPLY` if you want to hide Departments that have 0 employees; `OUTER APPLY` keeps them with `NULL`s.)*

---

## 4. Daily Practice Exercise
1. Rewrite a `NOT IN` query using `NOT EXISTS` and verify it handles `NULL`s safely.
2. Use `CROSS APPLY` to fetch each Customer and their **single most recent Order**.
