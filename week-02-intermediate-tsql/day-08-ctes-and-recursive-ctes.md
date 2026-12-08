# Day 08 — Common Table Expressions (CTEs) & Recursive CTEs

> **Goal:** Stop writing unreadable nested subqueries! Learn **what** a CTE is, **why** it makes complex queries clean, and **how** Recursive CTEs traverse multi-level hierarchies like Org Charts.

---

## 1. What Is a CTE (Common Table Expression)?

### What Is It? (Plain English)
A **CTE** is a **temporary, named result set** that exists **only for the duration of a single `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement**. Think of it like creating a clean helper variable for a query—starting with the `WITH` keyword.

### Why Is It Required?
Without CTEs, if you need to aggregate data and *then* filter or join that aggregated result, you end up with deeply nested subqueries inside `FROM (...)` that are painful to read and debug.
* **Readability:** Breaks a giant 50-line query into clean, top-to-bottom logical steps.
* **Reusability inside 1 query:** You can reference the same CTE multiple times in the main `SELECT` (e.g., comparing each employee against the CTE's department average).
* **Recursion:** Only a CTE can call **itself** to walk trees/hierarchies of unknown depth!

### Best Example: Nested Subquery (❌) vs. Clean CTE (✅)
*"Find all departments whose total payroll is above ₹200,000."*

```sql
-- ❌ HARD TO READ (Nested Subquery)
SELECT DeptSummary.DepartmentId, d.DepartmentName, DeptSummary.TotalPayroll
FROM (
    SELECT DepartmentId, SUM(Salary) AS TotalPayroll
    FROM hr.Employees
    WHERE IsActive = 1
    GROUP BY DepartmentId
) AS DeptSummary
JOIN hr.Departments AS d ON d.DepartmentId = DeptSummary.DepartmentId
WHERE DeptSummary.TotalPayroll > 200000;

-- ✅ CLEAN & READABLE (CTE)
WITH DeptSummary AS (
    SELECT DepartmentId, SUM(Salary) AS TotalPayroll
    FROM hr.Employees
    WHERE IsActive = 1
    GROUP BY DepartmentId
)
SELECT ds.DepartmentId, d.DepartmentName, ds.TotalPayroll
FROM DeptSummary AS ds
JOIN hr.Departments AS d ON d.DepartmentId = ds.DepartmentId
WHERE ds.TotalPayroll > 200000;
```

> ⚠️ **Common Beginner Mistake:** A CTE **only lasts for the very next statement**! If you put a `GO` or another `SELECT` in between, the CTE disappears. Also, if the statement *before* `WITH` didn't end with a semicolon `;`, SQL Server throws a syntax error—so many devs write `;WITH MyCTE AS (...)`.

---

## 2. Recursive CTEs (Walking Multi-Level Trees)

### What Is a Recursive CTE & Why Is It Required?
Suppose `hr.Employees` has a `ManagerId` column:
* Alice (`ManagerId = NULL`) → Bob reports to Alice → Charlie reports to Bob → Diana reports to Charlie.
* A normal `SELF JOIN` only goes **1 level deep**. What if the org chart is 5, 10, or 20 levels deep?
* A **Recursive CTE** has **2 parts** glued together by `UNION ALL`:
  1. **Anchor Member:** The starting top row(s) (e.g., CEO where `ManagerId IS NULL`).
  2. **Recursive Member:** Joins the table back to the CTE itself to find the next level down, repeating until 0 new rows are found!

### Best Example: Full Org Chart with Level & Path
```sql
;WITH OrgChart AS (
    -- 1. Anchor Member (Level 0: CEO / Top Managers)
    SELECT
        EmployeeId,
        FullName,
        ManagerId,
        0 AS Level,
        CAST(FullName AS NVARCHAR(1000)) AS ReportingPath
    FROM hr.Employees
    WHERE ManagerId IS NULL

    UNION ALL

    -- 2. Recursive Member (Finds direct reports of the previous level!)
    SELECT
        e.EmployeeId,
        e.FullName,
        e.ManagerId,
        oc.Level + 1,
        CAST(oc.ReportingPath + N' -> ' + e.FullName AS NVARCHAR(1000))
    FROM hr.Employees AS e
    INNER JOIN OrgChart AS oc ON e.ManagerId = oc.EmployeeId
)
SELECT EmployeeId, FullName, Level, ReportingPath
FROM OrgChart
ORDER BY ReportingPath
OPTION (MAXRECURSION 100); -- Safety guard against infinite loops if bad data has A->B->A!
```

**Sample Output:**
| EmployeeId | FullName | Level | ReportingPath |
| :--- | :--- | :--- | :--- |
| 1 | Alice | 0 | `Alice` |
| 2 | Bob | 1 | `Alice -> Bob` |
| 3 | Charlie | 2 | `Alice -> Bob -> Charlie` |

---

## 3. Daily Practice Exercise
1. Write a CTE named `CustomerTotals` that calculates each customer's total `Completed` spend, then select only customers who spent > `2,000`.
2. Write a Recursive CTE that generates numbers `1` through `10` (Anchor: `SELECT 1 AS n`, Recursive: `SELECT n + 1 WHERE n < 10`).
