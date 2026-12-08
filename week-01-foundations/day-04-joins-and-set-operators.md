# Day 04 — Joins Deep Dive & Set Operators (`UNION`, `INTERSECT`, `EXCEPT`)

> **Goal:** Combine data across normalized tables accurately—and avoid the #1 `LEFT JOIN` bug that accidentally turns a `LEFT JOIN` into an `INNER JOIN`!

---

## 1. The 5 Join Types at a Glance

| Join Type | What It Returns |
| :--- | :--- |
| **`INNER JOIN`** | Only rows with matching keys in **both** tables. |
| **`LEFT [OUTER] JOIN`** | **All** rows from the Left table + matching rows from Right (`NULL` if no match). |
| **`RIGHT [OUTER] JOIN`** | All rows from Right + matching from Left *(rarely used—prefer rewriting as `LEFT JOIN` for readability)*. |
| **`FULL [OUTER] JOIN`** | All rows from **both** tables (`NULL` where no match on either side). |
| **`CROSS JOIN`** | Cartesian product ($M \times N$ rows—great for generating test matrices/combinations). |

---

## 2. The Classic `LEFT JOIN` Trap (`ON` vs. `WHERE`)

Suppose you want **all Departments** and their **Active** employees (`IsActive = 1`):

```sql
-- ❌ BUG: Putting Right-table filter in WHERE turns LEFT JOIN into INNER JOIN!
-- Departments with 0 active employees are silently dropped because e.IsActive IS NULL!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.IsActive = 1;

-- ✅ CORRECT: Put Right-table filter inside the ON clause!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e
    ON d.DepartmentId = e.DepartmentId
   AND e.IsActive = 1;
```

### Anti-Join Pattern (Find Unmatched Rows)
```sql
-- Find Departments with ZERO employees
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.EmployeeId IS NULL;
```

---

## 3. Set Operators (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)

Rules: Both `SELECT` queries must have the **same number of columns** and **compatible data types**.

* **`UNION ALL`:** Combines all rows (keeps duplicates). **Always prefer `UNION ALL`** unless you specifically need deduplication—it avoids an expensive `Sort/Distinct`!
* **`UNION`:** Combines rows and **removes duplicates** (slower).
* **`INTERSECT`:** Returns rows present in **both** queries.
* **`EXCEPT`:** Returns rows in Query 1 that are **missing** from Query 2 (great for comparing two tables!).

---

## 4. Daily Practice Exercise
1. Write a `LEFT JOIN` showing all Departments and only employees hired in `2026` (putting the date filter in `ON`, not `WHERE`!).
2. Use `EXCEPT` to find Customers who exist in `2025` orders but not `2026` orders.
