# Day 03 — `SELECT`, Filtering, Sorting, `TOP`, `DISTINCT` & `NULL` Traps

> **Goal:** Learn how to read data cleanly, understand the **exact order SQL Server executes a query**, and master `NULL`—the #1 source of silent SQL bugs for beginners.

---

## 1. The Secret Behind Every Query: Logical Execution Order

You **write** a query starting with `SELECT`, **but SQL Server executes it in a completely different order**:

```text
Written Order                 Actual Execution Order
─────────────                 ──────────────────────
SELECT ...            ──▶     1. FROM        (Pick the table)
FROM ...              ──▶     2. WHERE       (Filter individual rows)
WHERE ...             ──▶     3. GROUP BY    (Group rows together)
GROUP BY ...          ──▶     4. HAVING      (Filter groups)
HAVING ...            ──▶     5. SELECT      (Pick columns & create aliases!)
ORDER BY ...          ──▶     6. DISTINCT    (Remove duplicates)
                              7. ORDER BY    (Sort the result)
                              8. TOP / OFFSET (Keep only the top N rows)
```

### Why Does This Matter to Beginners?
Look at this common beginner error:
```sql
-- ❌ ERROR: Invalid column name 'AnnualSalary'
SELECT EmployeeId, Salary * 12 AS AnnualSalary
FROM hr.Employees
WHERE AnnualSalary > 1000000;
```
**Why did it fail?** Because `WHERE` (Step 2) runs **before** `SELECT` (Step 5), so the alias `AnnualSalary` doesn't exist yet!  
**Fix:** Repeat the expression in `WHERE` (`WHERE Salary * 12 > 1000000`). *(Note: `ORDER BY AnnualSalary DESC` DOES work because `ORDER BY` runs in Step 7, after `SELECT`!)*

---

## 2. Reading, Filtering, Sorting & Removing Duplicates

```sql
-- ❌ AVOID in production: SELECT * fetches every column (even huge text/blobs)
SELECT * FROM hr.Employees;

-- ✅ BEST PRACTICE: List only the columns you actually need
SELECT DISTINCT TOP (5)
    EmployeeId,
    FullName,
    Salary,
    HireDate
FROM hr.Employees
WHERE IsActive = 1
  AND Salary BETWEEN 50000 AND 150000   -- Inclusive: >= 50000 AND <= 150000
  AND DepartmentId IN (1, 2, 3)         -- Matches any value in the list
  AND FullName LIKE N'A%'               -- Starts with 'A' (% = any characters)
ORDER BY Salary DESC, EmployeeId ASC;   -- Always add a unique tie-breaker (EmployeeId)!
```

---

## 3. Understanding `NULL` (The Biggest Beginner Trap!)

In SQL, **`NULL` does NOT mean `0`, and it does NOT mean `""` (empty text).**  
`NULL` means **"Missing / Unknown value."**

Because it means "Unknown", SQL uses **3-Valued Logic** (`TRUE`, `FALSE`, `UNKNOWN`):
* Is `Unknown = Unknown`? SQL says **"I don't know (`UNKNOWN`)"**—and `WHERE` only keeps rows where the condition is `TRUE`!

### Sample Table: `hr.Employees`
| EmployeeId | FullName | Status | ManagerId |
| :--- | :--- | :--- | :--- |
| 1 | Alice | `Active` | `NULL` |
| 2 | Bob | `Active` | `1` |
| 3 | Charlie | `NULL` | `1` |

```sql
-- ❌ BUG: Returns ZERO rows! (Alice's ManagerId is NULL, and "NULL = NULL" is UNKNOWN!)
SELECT FullName FROM hr.Employees WHERE ManagerId = NULL;

-- ✅ CORRECT: Always use IS NULL or IS NOT NULL
SELECT FullName FROM hr.Employees WHERE ManagerId IS NULL;
-- Returns: Alice

-- ❌ BUG: Trying to find everyone who is NOT 'Cancelled' accidentally DROPS Charlie (Status = NULL)!
SELECT FullName FROM hr.Employees WHERE Status <> 'Cancelled';

-- ✅ CORRECT: Explicitly include NULLs when using <> or !=
SELECT FullName FROM hr.Employees WHERE Status <> 'Cancelled' OR Status IS NULL;
```

---

## 4. Daily Practice Exercise
1. Insert 5 employees into `hr.Employees` (give 1 employee `DepartmentId` and leave `Salary` varied).
2. Write a query to find the **Top 3 highest-paid active employees** whose name contains `'a'` (`LIKE N'%a%'`).
3. Test `WHERE Salary * 12 > ...` in `WHERE` vs. `ORDER BY` to see the execution order in action!
