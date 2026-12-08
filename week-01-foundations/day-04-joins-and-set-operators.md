# Day 04 — Joins Deep Dive & Set Operators (`UNION`, `INTERSECT`, `EXCEPT`)

> **Goal:** Real-world data lives across multiple tables (`Customers`, `Orders`, `Departments`). Today you will visually see how **every Join type** works, avoid the #1 `LEFT JOIN` bug, and combine queries with Set Operators.

---

## 1. Visual Guide to Joins (With Sample Tables!)

Imagine two tiny tables:

**`Departments`**
| DepartmentId | DepartmentName |
| :--- | :--- |
| `1` | Engineering |
| `2` | HR |
| `3` | Marketing |

**`Employees`**
| EmployeeId | FullName | DepartmentId |
| :--- | :--- | :--- |
| `101` | Alice | `1` |
| `102` | Bob | `1` |
| `103` | Charlie | `NULL` *(No dept yet)* |

### How Each Join Behaves on These Two Tables

1. **`INNER JOIN`** — Only rows that match in **BOTH** tables (`Marketing` and `Charlie` are dropped):
   ```sql
   SELECT d.DepartmentName, e.FullName
   FROM hr.Departments AS d
   INNER JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId;
   ```
   | DepartmentName | FullName |
   | :--- | :--- |
   | Engineering | Alice |
   | Engineering | Bob |

2. **`LEFT JOIN`** — Keeps **ALL** rows from the Left table (`Departments`), putting `NULL` on the right if no match:
   ```sql
   SELECT d.DepartmentName, e.FullName
   FROM hr.Departments AS d
   LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId;
   ```
   | DepartmentName | FullName |
   | :--- | :--- |
   | Engineering | Alice |
   | Engineering | Bob |
   | **HR** | **`NULL`** |
   | **Marketing** | **`NULL`** |

3. **`FULL OUTER JOIN`** — Keeps **ALL** rows from **BOTH** tables (`HR`, `Marketing`, AND `Charlie`!).
4. **`CROSS JOIN`** — Multiplies every row of Table A with every row of Table B (3 Depts × 3 Employees = 9 rows). Used for generating test matrices or calendars.

---

## 2. The #1 `LEFT JOIN` Bug (`ON` vs. `WHERE`)

Suppose you want **all Departments** and their **Active** employees (`IsActive = 1`).
Watch what happens if you put `e.IsActive = 1` in the wrong place:

```sql
-- ❌ BUG: Putting e.IsActive = 1 in WHERE silently turns LEFT JOIN into INNER JOIN!
-- Why? For "HR" and "Marketing", e.IsActive is NULL. "WHERE NULL = 1" is FALSE, so HR & Marketing get deleted!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.IsActive = 1;

-- ✅ CORRECT: Filter the Right table inside the ON clause!
-- HR & Marketing stay in the result with NULL for FullName!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e
    ON d.DepartmentId = e.DepartmentId
   AND e.IsActive = 1;
```

### Bonus Pattern: Find Unmatched Rows (Anti-Join)
```sql
-- Find Departments that have ZERO employees
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.EmployeeId IS NULL;
```

---

## 3. Set Operators (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)

While `JOIN` combines tables **horizontally** (adding columns side by side), Set Operators stack two query results **vertically** (combining rows).

* **Rule:** Both `SELECT` statements must have the **same number of columns** and **compatible data types**.

| Operator | What It Does | Performance Tip |
| :--- | :--- | :--- |
| **`UNION ALL`** | Stacks all rows from Query 1 + Query 2 (keeps duplicates). | **Fastest!** Always use `UNION ALL` unless you *need* duplicates removed. |
| **`UNION`** | Stacks rows AND removes duplicates. | Slower (forces SQL Server to `Sort/Distinct` all rows). |
| **`INTERSECT`** | Keeps only rows that appear in **both** queries. | Great for finding overlapping records. |
| **`EXCEPT`** | Keeps rows from Query 1 that are **missing** in Query 2. | Great for data-diffing ("What rows are in Staging but not Prod?"). |

---

## 4. Daily Practice Exercise
1. Write a `LEFT JOIN` between `sales.Customers` and `sales.Orders` to list **every customer** and their orders—filtering only `Completed` orders inside `ON` so customers with 0 completed orders still appear!
2. Write an Anti-Join (`WHERE o.OrderId IS NULL`) to find customers who have **never** placed an order.
