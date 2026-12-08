# Day 26 — Modern SQL Server (2022 / 2025) T-SQL Features

> **Goal:** Write cleaner, shorter, modern T-SQL using the latest functions introduced in **SQL Server 2022 and 2025** (`GENERATE_SERIES`, `DATE_BUCKET`, `GREATEST`/`LEAST`, `IS DISTINCT FROM`, and `WINDOW` clause).

---

## 1. `GENERATE_SERIES(start, stop, step)` (Replaces Recursive Number CTEs!)
* **What it is:** Instantly generates a sequence of numbers without a Recursive CTE or Tally table.
```sql
-- Generate numbers 1 to 10
SELECT value AS Num FROM GENERATE_SERIES(1, 10, 1);

-- Generate a 7-day calendar starting Dec 1, 2026
SELECT DATEADD(DAY, value, CAST('2026-12-01' AS DATE)) AS CalendarDate
FROM GENERATE_SERIES(0, 6, 1);
```

---

## 2. `DATE_BUCKET()` (Time-Series Grouping)
* **What it is:** Groups timestamps into clean fixed intervals (15-min, 1-hour, 1-week) for dashboards & IoT analytics.
```sql
SELECT
    DATE_BUCKET(MINUTE, 15, OrderDate) AS IntervalStart,
    COUNT(*) AS OrderCount
FROM sales.Orders
GROUP BY DATE_BUCKET(MINUTE, 15, OrderDate);
```

---

## 3. `GREATEST()`, `LEAST()`, `IS DISTINCT FROM` & `WINDOW` Clause
```sql
-- 1. GREATEST / LEAST across multiple columns in the same row
SELECT ProductId, GREATEST(ListPrice, PromoPrice, CostPrice) AS MaxVal FROM dbo.Products;

-- 2. IS [NOT] DISTINCT FROM: Null-safe equality! (Treats NULL = NULL as TRUE!)
SELECT * FROM dbo.OrderAudit WHERE NewStatus IS DISTINCT FROM OldStatus;

-- 3. Reusable WINDOW clause (define OVER spec once!)
SELECT
    CustomerId, OrderId, TotalAmount,
    SUM(TotalAmount) OVER w AS RunningTotal,
    AVG(TotalAmount) OVER w AS RunningAvg
FROM sales.Orders
WINDOW w AS (PARTITION BY CustomerId ORDER BY OrderDate, OrderId ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW);
```

*(Also note **SQL Server 2022+ `STRING_SPLIT(text, ',', 1)`** returning `ordinal`, and **SQL Server 2025 / Azure SQL native `JSON` type & Vector / AI functions**!)*

---

## 4. Daily Practice Exercise
Run `GENERATE_SERIES(1, 12, 1)` to generate the 12 months of `2026` and `LEFT JOIN` it to `lab1.Orders` to show monthly revenue (including `0` for months with no orders!).
