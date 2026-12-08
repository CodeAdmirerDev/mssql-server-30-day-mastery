# Day 03 — `SELECT`, Filtering, Sorting, `TOP`, `DISTINCT` & `NULL` Traps

> **Goal:** Learn how SQL Server reads your `SELECT` query step by step, how to filter and sort reliably, and why **`NULL`** behaves differently from `0` or empty text.

---

## 1. Logical Execution Order (Why Queries Sometimes Throw Unexpected Errors)

### What Is It?
Even though you **write** `SELECT` at the top of your query, SQL Server **processes** the clauses in a strict internal order:

```text
Written Order                 Actual Execution Order
─────────────                 ──────────────────────
SELECT ...            ──▶     1. FROM        (Pick the table)
FROM ...              ──▶     2. WHERE       (Filter individual rows)
WHERE ...             ──▶     3. GROUP BY    (Group rows together)
GROUP BY ...          ──▶     4. HAVING      (Filter groups)
HAVING ...            ──▶     5. SELECT      (Pick columns & create aliases!)
ORDER BY ...          ──▶     6. DISTINCT    (Remove duplicate rows)
                              7. ORDER BY    (Sort the result)
                              8. TOP / OFFSET (Keep only the top N rows)
```

### Why Is Knowing This Useful?
Beginners constantly hit this error:
```sql
-- ❌ FAILS: Invalid column name 'AnnualSalary'
SELECT EmployeeId, Salary * 12 AS AnnualSalary
FROM hr.Employees
WHERE AnnualSalary > 1000000;
```
**Why?** Because `WHERE` (Step 2) runs **before** `SELECT` (Step 5)—so the alias `AnnualSalary` hasn't been created yet!  
**Fix:** Repeat `Salary * 12` in `WHERE`. Meanwhile, `ORDER BY AnnualSalary DESC` **works** because `ORDER BY` (Step 7) runs *after* `SELECT` (Step 5)!

---

## 2. Filtering, Sorting, `DISTINCT` & `TOP`

### Best Example
```sql
-- ❌ BAD: SELECT * fetches every column (wasting RAM & network)
SELECT * FROM hr.Employees;

-- ✅ GOOD: Explicit columns + clear filters + deterministic sort
SELECT DISTINCT TOP (5)
    EmployeeId,
    FullName,
    Salary,
    HireDate
FROM hr.Employees
WHERE IsActive = 1
  AND Salary BETWEEN 50000 AND 150000   -- Inclusive: 50000 <= Salary <= 150000
  AND DepartmentId IN (1, 2, 3)         -- Matches any value in the list
  AND FullName LIKE N'A%'               -- Starts with 'A' (% = 0 or more chars, _ = exactly 1 char)
ORDER BY Salary DESC, EmployeeId ASC;   -- Tie-breaker ensures consistent order on ties!
```

### Why Add a Tie-Breaker (`EmployeeId ASC`) in `ORDER BY`?
If two employees both earn `90,000`, without a unique tie-breaker, SQL Server can return them in a random order on different runs—breaking pagination!

---

## 3. `NULL` & 3-Valued Logic (The #1 Beginner Trap!)

### What Is `NULL`?
In SQL, **`NULL` does NOT mean `0` and does NOT mean `""` (empty string).**  
`NULL` means **"Unknown / Missing."**

### Why Is It Tricky?
Because `NULL` means "Unknown", comparing anything to `NULL` with `=` or `<>` gives **`UNKNOWN`** (neither True nor False!). And `WHERE` **only keeps rows where the condition is `TRUE`**.

### Best Example
Suppose `hr.Employees` has 3 rows:
| EmployeeId | FullName | Status | ManagerId |
| :--- | :--- | :--- | :--- |
| 1 | Alice | `'Active'` | `NULL` |
| 2 | Bob | `'Active'` | `1` |
| 3 | Charlie | `NULL` | `1` |

```sql
-- ❌ BUG: Returns ZERO rows! ("NULL = NULL" is UNKNOWN, not TRUE!)
SELECT FullName FROM hr.Employees WHERE ManagerId = NULL;

-- ✅ CORRECT: Always use IS NULL or IS NOT NULL
SELECT FullName FROM hr.Employees WHERE ManagerId IS NULL;
-- Output: Alice

-- ❌ BUG: Trying to find everyone NOT 'Cancelled' accidentally DROPS Charlie (Status is NULL)!
SELECT FullName FROM hr.Employees WHERE Status <> 'Cancelled';
-- Output: Alice, Bob (Charlie is missing!)

-- ✅ CORRECT: Explicitly include NULLs when using <> or !=
SELECT FullName FROM hr.Employees WHERE Status <> 'Cancelled' OR Status IS NULL;
-- Output: Alice, Bob, Charlie
```

---

## 4. Daily Practice Exercise
1. Insert 5 sample employees into `hr.Employees` (varying Salaries and Names).
2. Query the **Top 3 highest-paid active employees** whose name starts with `'A'` or `'P'`.
3. Write a query checking `WHERE Salary * 12 > 1000000 ORDER BY AnnualSalary DESC` to see execution order firsthand.
