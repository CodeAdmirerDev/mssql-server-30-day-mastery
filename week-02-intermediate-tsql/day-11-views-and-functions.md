# Day 11 — Views, Indexed Views & User-Defined Functions (UDFs)

> **Goal:** Learn how to package reusable queries into **Views**, supercharge aggregations with **Indexed Views**, and understand **why Scalar UDFs often kill SQL Server performance** (and how Inline TVFs fix it!).

---

## 1. Views (`CREATE VIEW`)

### What Is a View & Why Is It Useful?
A **View** is a **saved `SELECT` query** that behaves like a virtual table. It stores **zero data** (unless indexed)—every time you query the View, SQL Server runs its underlying `SELECT`.
* **Why use Views?**
  1. **Simplify complexity:** Hide a 5-table `JOIN` behind `SELECT * FROM sales.vw_OrderSummary`.
  2. **Security:** Expose `EmployeeId, FullName, DepartmentName` in a View while hiding `Salary` and `SSN`!

```sql
CREATE OR ALTER VIEW hr.vw_ActiveEmployees
AS
SELECT
    e.EmployeeId,
    e.FullName,
    d.DepartmentName,
    e.HireDate
FROM hr.Employees AS e
JOIN hr.Departments AS d ON e.DepartmentId = d.DepartmentId
WHERE e.IsActive = 1;
GO

-- Query it just like a table!
SELECT EmployeeId, FullName, DepartmentName FROM hr.vw_ActiveEmployees;
```

### Indexed Views (Materialized Views in SQL Server)
* If you add **`WITH SCHEMABINDING`** (locks underlying table schemas from breaking the View) and create a **`UNIQUE CLUSTERED INDEX`** on the View, SQL Server **physically stores and auto-updates** the View's aggregated results on disk! Great for pre-computing `SUM`/`COUNT_BIG(*)` on millions of rows.

---

## 2. User-Defined Functions (UDFs): Scalar vs. Inline TVF vs. MSTVF

### A. Scalar UDF (`RETURNS INT` / `DECIMAL`) — ⚠️ Use With Caution!
* **What it is:** Takes inputs, returns **one single value**.
* **Why it can be slow:** Historically (pre-SQL 2019, or when ineligible for SQL 2019+ *Scalar UDF Inlining*), calling a Scalar UDF in `SELECT` or `WHERE` executes it **row-by-row (RBAR: Row By Agonizing Row)**—turning a 50ms query on 100,000 rows into a 15-second query!

### B. Inline Table-Valued Function (`iTVF`) — ✅ The Pro-Dev Gold Standard!
* **What it is:** Returns a `TABLE` using a **single `RETURN (SELECT ...)`** statement (no `BEGIN...END`, no `@temp` table).
* **Why it's blazing fast:** SQL Server **inlines** an `iTVF` directly into the caller's Execution Plan (just like a parameterized View!), using indexes and parallelism at full speed!

```sql
-- ✅ FAST: Inline Table-Valued Function (Parameterized View!)
CREATE OR ALTER FUNCTION sales.fn_GetCustomerOrders (@CustomerId INT)
RETURNS TABLE
AS
RETURN
(
    SELECT OrderId, OrderDate, Status, TotalAmount
    FROM sales.Orders
    WHERE CustomerId = @CustomerId
);
GO

-- Use directly with CROSS APPLY!
SELECT c.FullName, o.OrderId, o.TotalAmount
FROM sales.Customers AS c
CROSS APPLY sales.fn_GetCustomerOrders(c.CustomerId) AS o;
```

### C. Multi-Statement TVF (`MSTVF`) — Avoid When Possible
Uses `RETURNS @Result TABLE (...) BEGIN ... END`. Because SQL Server often guesses `@Result` has only 1 or 100 rows (poor cardinality estimates), it can pick terrible join plans—always prefer an **Inline TVF**!

---

## 3. Daily Practice Exercise
1. Create `sales.vw_CompletedOrders` and query it.
2. Convert a `Top 3 Orders` query into an **Inline TVF** taking `@CustomerId INT` and call it via `OUTER APPLY`.
