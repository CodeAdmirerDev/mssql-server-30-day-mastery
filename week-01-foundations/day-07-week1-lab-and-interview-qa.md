# Day 07 — Week 1 Hands-On Lab & Top 10 Interview Questions

---

## Part 1: Week 1 Capstone Lab (30 Minutes)

Run this end-to-end script in `LearningDB` to practice everything from Days 01–06:

```sql
-- 1. Create Schema & Normalized Tables
IF SCHEMA_ID('lab1') IS NULL EXEC('CREATE SCHEMA lab1');
GO

CREATE TABLE lab1.Customers (
    CustomerId INT IDENTITY(1,1) PRIMARY KEY,
    FullName   NVARCHAR(100) NOT NULL,
    Email      NVARCHAR(150) NOT NULL UNIQUE,
    Country    VARCHAR(50)   NOT NULL DEFAULT ('India')
);

CREATE TABLE lab1.Orders (
    OrderId     INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId  INT NOT NULL FOREIGN KEY REFERENCES lab1.Customers(CustomerId),
    OrderDate   DATETIME2(3) NOT NULL DEFAULT (SYSUTCDATETIME()),
    Status      VARCHAR(20)  NOT NULL CHECK (Status IN ('Pending', 'Completed', 'Cancelled')),
    TotalAmount DECIMAL(18,2) NOT NULL CHECK (TotalAmount >= 0)
);
GO

-- 2. Seed Sample Data & Write Queries:
-- A) Find customers with ZERO orders (use NOT EXISTS)
-- B) Show each customer's Total Orders, Completed Revenue, and Cancelled Count (Conditional Aggregation)
-- C) Show each customer + their Top 2 largest orders (OUTER APPLY)
```

---

## Part 2: Week 1 Top 10 Interview Questions (MAANG & Top MNCs)

1. **What is the logical execution order of a `SELECT` query, and why can't you use a `SELECT` column alias in `WHERE`?**
   * *Answer:* `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → TOP`. Because `WHERE` runs before `SELECT`, aliases don't exist yet in `WHERE` (they *do* exist in `ORDER BY`).
2. **Why does `SELECT *` hurt SQL Server performance?**
   * *Answer:* Breaks Covering Indexes (forces Key Lookups), wastes network/buffer pool memory, and breaks applications if table columns change.
3. **Why is `DATETIME2` preferred over legacy `DATETIME`, and `NEWSEQUENTIALID()` over `NEWID()` for Primary Keys?**
   * *Answer:* `DATETIME2` has higher precision (`100ns`), smaller storage (`6–8 bytes`), and wider date range (`0001–9999`). `NEWID()` generates random GUIDs that cause severe **page splits and index fragmentation**; `NEWSEQUENTIALID()` generates sequential GUIDs.
4. **How can a `WHERE` clause accidentally turn a `LEFT JOIN` into an `INNER JOIN`?**
   * *Answer:* Filtering on a Right-table column inside `WHERE` (e.g., `WHERE right.Status = 'Active'`) drops `NULL` unmatched rows. Put Right-table filters inside the **`ON`** clause instead.
5. **Why is `NOT EXISTS` safer than `NOT IN`?**
   * *Answer:* If the `NOT IN` subquery returns even **one `NULL`**, the entire `NOT IN` evaluates to `UNKNOWN` and returns **0 rows**. `NOT EXISTS` handles `NULL`s safely and short-circuits on the first match.
6. **What is the difference between `UNION` and `UNION ALL`?**
   * *Answer:* `UNION ALL` appends results directly (fast); `UNION` sorts/hashes to remove duplicates (slower). Always use `UNION ALL` unless deduplication is required.
7. **Compare `WHERE` vs. `HAVING`.**
   * *Answer:* `WHERE` filters raw rows *before* `GROUP BY`; `HAVING` filters grouped aggregates *after* `GROUP BY`.
8. **What is the difference between `COUNT(*)` and `COUNT(ColumnName)`?**
   * *Answer:* `COUNT(*)` counts all rows including `NULL`s; `COUNT(ColumnName)` skips `NULL` values.
9. **When would you use `CROSS APPLY` instead of `INNER JOIN`?**
   * *Answer:* When joining to a table-valued function or correlated subquery that needs per-row filtering/limits—like **"Top 3 recent orders per customer."**
10. **What are the 4 system databases in SQL Server, and what is `tempdb` used for?**
    * *Answer:* `master`, `model`, `msdb`, `tempdb`. `tempdb` stores `#TempTables`, table variables, sort/hash spills, and row versions (`RCSI`), and is rebuilt on every restart.
