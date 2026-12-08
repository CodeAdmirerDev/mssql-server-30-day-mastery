# Day 07 — Week 1 Hands-On Lab & Top 10 Interview Questions

> **Goal:** Put everything from Days 01–06 together by building a mini E-Commerce database from scratch, running real business queries, and reviewing the Top 10 Week 1 Interview Questions.

---

## Part 1: Complete Week 1 Hands-On Lab (30 Minutes)

### Step 1: Create the Schema, Tables & Sample Data
Run this complete setup script in `LearningDB`:

```sql
USE LearningDB;
GO

IF SCHEMA_ID('lab1') IS NULL EXEC('CREATE SCHEMA lab1');
GO

CREATE TABLE lab1.Customers (
    CustomerId INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Lab1_Customers PRIMARY KEY,
    FullName   NVARCHAR(100)     NOT NULL,
    Email      NVARCHAR(150)     NOT NULL CONSTRAINT UQ_Lab1_Email UNIQUE,
    Country    VARCHAR(50)       NOT NULL CONSTRAINT DF_Lab1_Country DEFAULT ('India')
);

CREATE TABLE lab1.Orders (
    OrderId     INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Lab1_Orders PRIMARY KEY,
    CustomerId  INT               NOT NULL CONSTRAINT FK_Lab1_Orders_Cust FOREIGN KEY REFERENCES lab1.Customers(CustomerId),
    OrderDate   DATETIME2(3)      NOT NULL CONSTRAINT DF_Lab1_OrderDate DEFAULT (SYSUTCDATETIME()),
    Status      VARCHAR(20)       NOT NULL CONSTRAINT CK_Lab1_Status CHECK (Status IN ('Pending', 'Completed', 'Cancelled')),
    TotalAmount DECIMAL(18,2)     NOT NULL CONSTRAINT CK_Lab1_Amount CHECK (TotalAmount >= 0)
);
GO

INSERT INTO lab1.Customers (FullName, Email, Country) VALUES
(N'Aarav Sharma',  N'aarav@example.com',  'India'),
(N'Priya Nair',    N'priya@example.com',  'India'),
(N'John Miller',   N'john@example.com',   'USA'),
(N'Sara Jenkins',  N'sara@example.com',   'UK'); -- Has 0 orders!

INSERT INTO lab1.Orders (CustomerId, OrderDate, Status, TotalAmount) VALUES
(1, '2026-11-01', 'Completed', 1500.00),
(1, '2026-11-15', 'Completed', 2500.00),
(1, '2026-12-01', 'Cancelled',  400.00),
(2, '2026-11-20', 'Pending',    900.00),
(3, '2026-12-02', 'Completed', 3200.00);
GO
```

### Step 2: Solve These 4 Challenges (Then Check Solutions Below)
1. **Find customers with ZERO orders** (use `NOT EXISTS`).
2. **Show every customer** alongside their `Completed` orders only (keep `Sara` and `Priya` in the output!).
3. **Customer Summary Report:** Show `FullName`, `TotalOrders`, `CompletedRevenue`, and `CancelledCount` in one query.
4. **Top 1 Largest Order Per Customer:** Use `OUTER APPLY` to show each customer and their single highest `TotalAmount` order.

<details>
<summary><strong>Click to reveal Lab Solutions</strong></summary>

```sql
-- 1. Customers with ZERO orders (Sara Jenkins)
SELECT c.CustomerId, c.FullName
FROM lab1.Customers AS c
WHERE NOT EXISTS (
    SELECT 1 FROM lab1.Orders AS o WHERE o.CustomerId = c.CustomerId
);

-- 2. Every customer + their Completed orders (filter in ON, not WHERE!)
SELECT c.FullName, o.OrderId, o.TotalAmount
FROM lab1.Customers AS c
LEFT JOIN lab1.Orders AS o
    ON c.CustomerId = o.CustomerId
   AND o.Status = 'Completed';

-- 3. Customer Summary Report (Conditional Aggregation)
SELECT
    c.FullName,
    COUNT(o.OrderId) AS TotalOrders,
    SUM(CASE WHEN o.Status = 'Completed' THEN o.TotalAmount ELSE 0 END) AS CompletedRevenue,
    SUM(CASE WHEN o.Status = 'Cancelled' THEN 1 ELSE 0 END) AS CancelledCount
FROM lab1.Customers AS c
LEFT JOIN lab1.Orders AS o ON c.CustomerId = o.CustomerId
GROUP BY c.CustomerId, c.FullName;

-- 4. Top 1 Largest Order per Customer
SELECT c.FullName, topOrd.OrderId, topOrd.TotalAmount
FROM lab1.Customers AS c
OUTER APPLY (
    SELECT TOP (1) o.OrderId, o.TotalAmount
    FROM lab1.Orders AS o
    WHERE o.CustomerId = c.CustomerId
    ORDER BY o.TotalAmount DESC
) AS topOrd;
```
</details>

---

## Part 2: Week 1 Top 10 Interview Questions (MAANG & Top MNCs)

1. **What is the logical execution order of a `SELECT` query, and why can't you use a `SELECT` alias in `WHERE`?**
   * *Answer:* `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → TOP`. `WHERE` runs before `SELECT`, so aliases don't exist yet in `WHERE` (they *do* exist in `ORDER BY`).
2. **Why is `SELECT *` considered a bad practice in production?**
   * *Answer:* It pulls unnecessary columns over the network, wastes Buffer Pool RAM, prevents SQL Server from using Covering Indexes, and breaks application code if table schemas change.
3. **Why should you use `DECIMAL` instead of `FLOAT` for money, and `DATETIME2` instead of `DATETIME`?**
   * *Answer:* `FLOAT` is binary floating-point (approximate—causes rounding errors); `DECIMAL` is exact. `DATETIME2` has higher precision (`100ns`), wider year range (`0001–9999`), and smaller storage than legacy `DATETIME`.
4. **How can a `WHERE` clause accidentally turn a `LEFT JOIN` into an `INNER JOIN`?**
   * *Answer:* Filtering on a Right-table column inside `WHERE` removes rows where the Right table is `NULL`. Always place Right-table filters inside the `ON` clause of a `LEFT JOIN`.
5. **Why is `NOT EXISTS` safer than `NOT IN`?**
   * *Answer:* If the `NOT IN` subquery returns even one `NULL`, the entire condition evaluates to `UNKNOWN` and returns **0 rows**. `NOT EXISTS` handles `NULL`s safely and short-circuits on the first match.
6. **What is the difference between `UNION` and `UNION ALL`?**
   * *Answer:* `UNION ALL` appends all rows (fast); `UNION` sorts/hashes to remove duplicates (slower). Prefer `UNION ALL` unless deduplication is needed.
7. **Explain `WHERE` vs. `HAVING`.**
   * *Answer:* `WHERE` filters individual rows *before* `GROUP BY`; `HAVING` filters grouped buckets *after* `GROUP BY`.
8. **What is the difference between `COUNT(*)` and `COUNT(ColumnName)`?**
   * *Answer:* `COUNT(*)` counts all rows including `NULL`s; `COUNT(ColumnName)` skips `NULL` values.
9. **When would you use `CROSS APPLY` / `OUTER APPLY` instead of a regular `JOIN`?**
   * *Answer:* When you need to evaluate a table-valued function or a correlated subquery per outer row—such as *"Top 3 recent orders per customer."*
10. **What are the 4 system databases in SQL Server, and what is `tempdb` used for?**
    * *Answer:* `master` (instance metadata), `model` (new DB template), `msdb` (jobs/backups), `tempdb` (temporary workspace for `#TempTables`, sorts, hashes, and row versioning—rebuilt on every restart).
