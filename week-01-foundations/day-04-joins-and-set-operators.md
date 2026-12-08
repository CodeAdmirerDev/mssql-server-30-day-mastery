# Day 04 — Joins Deep Dive & Set Operators (`UNION`, `INTERSECT`, `EXCEPT`)

> **Goal:** Understand **why** data is split across tables (from Day 02 Normalization!) and **how** to recombine it accurately using Joins & Set Operators—without falling into the #1 `LEFT JOIN` trap.

---

## 1. Why Do We Need Joins?

Because of Normalization (Day 02), `Employees` only stores `DepartmentId = 1` instead of repeating `"Engineering"` 200 times. When you want a report showing **both** the Employee's name and their Department's name, you use a **`JOIN`** to stitch those tables back together side-by-side.

---

## 2. Visual Guide to Every Join Type

Let's use two tiny sample tables so you can see the exact output of every join:

**`Departments` (Left Table)**
| DepartmentId | DepartmentName |
| :--- | :--- |
| `1` | Engineering |
| `2` | HR |
| `3` | Marketing |

**`Employees` (Right Table)**
| EmployeeId | FullName | DepartmentId | IsActive |
| :--- | :--- | :--- | :--- |
| `101` | Alice | `1` | `1` |
| `102` | Bob | `1` | `0` |
| `103` | Charlie | `NULL` *(Unassigned)* | `1` |

### A. `INNER JOIN`
* **What it is:** Keeps **only** rows that have a matching ID in **both** tables.
* **When to use:** *"Show me employees who belong to a valid department."* (`HR`, `Marketing`, and `Charlie` are excluded.)
```sql
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
INNER JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId;
```
| DepartmentName | FullName |
| :--- | :--- |
| Engineering | Alice |
| Engineering | Bob |

### B. `LEFT JOIN` (Most Common!)
* **What it is:** Keeps **100% of the Left table**, and fills in matching Right-table columns (or `NULL` if there is no match).
* **When to use:** *"Show me ALL departments, even if they have 0 employees!"*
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

### C. `RIGHT JOIN`, `FULL OUTER JOIN`, `CROSS JOIN` & `SELF JOIN`
* **`RIGHT JOIN`:** Opposite of `LEFT JOIN` (keeps all Right-table rows). *Tip: Most teams prefer rewriting as `LEFT JOIN` so queries always read cleanly left-to-right.*
* **`FULL OUTER JOIN`:** Keeps **all** rows from **both** tables (`HR`, `Marketing`, AND `Charlie`!).
* **`CROSS JOIN`:** Pairs every row of Table A with every row of Table B (3 × 3 = 9 rows). Great for generating combinations (e.g., all Store × Product pairs).
* **`SELF JOIN`:** Joins a table to *itself* (e.g., `Employees AS e LEFT JOIN Employees AS m ON e.ManagerId = m.EmployeeId` to show each employee's manager!).

---

## 3. The #1 `LEFT JOIN` Trap (`ON` vs. `WHERE`)

Suppose you want **all Departments** and **only their Active (`IsActive = 1`) employees**.

```sql
-- ❌ BUG: Putting Right-table filter in WHERE silently turns LEFT JOIN into INNER JOIN!
-- Why? For HR and Marketing, e.IsActive is NULL. "WHERE NULL = 1" is FALSE, so HR & Marketing vanish!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.IsActive = 1;

-- ✅ CORRECT: Put Right-table filter inside the ON clause!
-- HR & Marketing stay in the output with NULL for FullName, and Bob (IsActive=0) is excluded!
SELECT d.DepartmentName, e.FullName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e
    ON d.DepartmentId = e.DepartmentId
   AND e.IsActive = 1;
```

### Anti-Join Pattern (Find Unmatched Rows)
```sql
-- Find Departments that have ZERO employees
SELECT d.DepartmentId, d.DepartmentName
FROM hr.Departments AS d
LEFT JOIN hr.Employees AS e ON d.DepartmentId = e.DepartmentId
WHERE e.EmployeeId IS NULL;
-- Output: HR, Marketing
```

---

## 4. Set Operators (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)

* **What they are:** While `JOIN` combines tables **horizontally** (side-by-side), Set Operators stack two query results **vertically** (one on top of another).
* **Rule:** Both queries must return the **exact same number of columns** with compatible data types.

| Operator | What It Does | When to Use It |
| :--- | :--- | :--- |
| **`UNION ALL`** | Stacks all rows from Query 1 + Query 2 (keeps duplicates). | **Default choice!** Fastest because SQL Server doesn't waste CPU sorting/deduplicating. |
| **`UNION`** | Stacks rows AND removes duplicates. | Only when you specifically need unique rows across both sets. |
| **`INTERSECT`** | Keeps only rows present in **both** queries. | *"Which customers bought in BOTH 2025 and 2026?"* |
| **`EXCEPT`** | Keeps rows in Query 1 that are **missing** from Query 2. | *"Which customers bought in 2025, EXCEPT did NOT buy in 2026?"* |

---

## 5. Daily Practice Exercise
1. Run a `LEFT JOIN` between `sales.Customers` and `sales.Orders` filtering `Status = 'Completed'` inside `ON` (verify customers with 0 completed orders still appear!).
2. Use `EXCEPT` to compare two `SELECT` queries.
