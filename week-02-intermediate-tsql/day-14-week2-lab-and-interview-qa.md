# Day 14 — Week 2 Hands-On Lab & Top 10 Interview Questions

---

## Part 1: Week 2 Capstone Lab (30 Minutes)

Using `lab1.Customers` and `lab1.Orders` from Day 07, solve these 4 intermediate challenges:

1. **Deduplication (Day 09):** Insert a duplicate order row or customer email into a staging table `#StagingCustomers` and delete duplicates using `ROW_NUMBER()` + `CTE`.
2. **Running Total & `LAG` (Day 10):** Write a query on `lab1.Orders` showing each customer's `OrderId`, `OrderDate`, `TotalAmount`, **fast in-memory Running Total** (`ROWS BETWEEN`), and `PreviousOrderAmount` (`LAG`).
3. **Inline TVF (Day 11):** Create `lab1.fn_CustomerOrdersByStatus(@CustomerId INT, @Status VARCHAR(20))` returning matching orders, and query it via `CROSS APPLY`.
4. **Stored Procedure (Day 12):** Create `lab1.usp_GetCustomerSpend` taking `@CustomerId INT` and returning `@TotalCompleted DECIMAL(18,2) OUTPUT`.

<details>
<summary><strong>Click to reveal Lab Solutions</strong></summary>

```sql
-- 2. Running Total + LAG per Customer
SELECT
    CustomerId,
    OrderId,
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        PARTITION BY CustomerId
        ORDER BY OrderDate, OrderId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningTotal,
    LAG(TotalAmount, 1, 0) OVER (
        PARTITION BY CustomerId
        ORDER BY OrderDate, OrderId
    ) AS PrevOrderAmount
FROM lab1.Orders;
GO

-- 3. Inline TVF
CREATE OR ALTER FUNCTION lab1.fn_CustomerOrdersByStatus
(
    @CustomerId INT,
    @Status     VARCHAR(20)
)
RETURNS TABLE
AS
RETURN
(
    SELECT OrderId, OrderDate, TotalAmount
    FROM lab1.Orders
    WHERE CustomerId = @CustomerId AND Status = @Status
);
GO

SELECT c.FullName, o.OrderId, o.TotalAmount
FROM lab1.Customers AS c
CROSS APPLY lab1.fn_CustomerOrdersByStatus(c.CustomerId, 'Completed') AS o;
GO

-- 4. Stored Procedure with OUTPUT
CREATE OR ALTER PROCEDURE lab1.usp_GetCustomerSpend
    @CustomerId     INT,
    @TotalCompleted DECIMAL(18,2) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT @TotalCompleted = COALESCE(SUM(TotalAmount), 0)
    FROM lab1.Orders
    WHERE CustomerId = @CustomerId AND Status = 'Completed';
END;
GO
```
</details>

---

## Part 2: Week 2 Top 10 Interview Questions (MAANG & Top MNCs)

1. **What is the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`?**
   * *Answer:* For ties `[100, 100, 90]`: `ROW_NUMBER` = `1, 2, 3` (unique); `RANK` = `1, 1, 3` (skips 2); `DENSE_RANK` = `1, 1, 2` (no gaps—best for Nth highest salary).
2. **How do you delete duplicate rows from a table while keeping only the latest record?**
   * *Answer:* Wrap `ROW_NUMBER() OVER (PARTITION BY KeyCols ORDER BY UpdatedAt DESC)` in a CTE and run `DELETE FROM CTE WHERE rn > 1`.
3. **Why should you write `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` in a Running Total window function?**
   * *Answer:* Without it, SQL Server defaults to `RANGE BETWEEN ...`, which can spill to `tempdb` on disk and run dramatically slower than in-memory `ROWS`.
4. **How do `LAG()` and `LEAD()` improve performance over `SELF JOIN`s?**
   * *Answer:* They access previous/next rows in **one single ordered scan**, avoiding expensive N-to-N self-joins.
5. **What is the difference between an Inline Table-Valued Function (`iTVF`) and a Multi-Statement TVF (`MSTVF`)?**
   * *Answer:* An `iTVF` has a single `RETURN (SELECT ...)` and is **inlined** into the caller's execution plan (fast, accurate cardinality); an `MSTVF` uses a `@table` variable with poor row estimates and often causes bad join plans.
6. **Why are Scalar UDFs historically dangerous in `SELECT` or `WHERE`, and what changed in SQL Server 2019+?**
   * *Answer:* They execute row-by-row (RBAR) and prevent parallel execution. SQL Server 2019+ introduced *Scalar UDF Inlining* for eligible functions, though `iTVF`s remain the safest standard.
7. **Why should you never prefix user Stored Procedures with `sp_`?**
   * *Answer:* `sp_` is reserved for system procedures in `master`—SQL Server checks `master` first on every call before checking your database.
8. **What is a Table-Valued Parameter (TVP), and what keyword is mandatory when declaring it in a Stored Procedure?**
   * *Answer:* A TVP passes an entire table of rows to an SP in 1 network round-trip; it **must** be declared **`READONLY`**.
9. **What are `inserted` and `deleted` tables in a SQL Server Trigger, and what is the most common Trigger bug?**
   * *Answer:* Virtual tables holding new (`inserted`) and old (`deleted`) rows. The #1 bug is assuming only 1 row was modified (`SELECT @id = Id FROM inserted`) instead of writing set-based joins.
10. **What is the difference between `AFTER` and `INSTEAD OF` triggers?**
    * *Answer:* `AFTER` runs after the DML statement succeeds (audit/validation); `INSTEAD OF` replaces the DML action completely (used for updatable Views or Soft Deletes).
