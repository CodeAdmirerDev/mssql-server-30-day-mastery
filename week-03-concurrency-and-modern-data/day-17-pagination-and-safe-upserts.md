# Day 17 — Pagination (`OFFSET/FETCH` vs. Keyset) & Safe Upserts

> **Goal:** Build API pagination that stays fast at **50 million rows**, and learn how to write **"Update if exists, else Insert" (Upsert)** without concurrency race conditions.

---

## 1. Pagination: `OFFSET/FETCH` vs. Keyset (Seek) Pagination

### What Is Pagination & Why Does `OFFSET` Slow Down?
When an API shows 20 orders per page:
* **`OFFSET 0 FETCH NEXT 20`** (Page 1) is fast.
* **`OFFSET 1000000 FETCH NEXT 20`** (Page 50,001) is **slow**—because SQL Server still has to read and throw away the first 1,000,000 rows!

### ✅ Solution: Keyset (Seek) Pagination
Pass the **last seen `(OrderDate, OrderId)`** from Page 1 to Page 2. SQL Server jumps straight to the exact spot using the index in milliseconds!

```sql
-- Page 1: Get first 20 newest orders
SELECT TOP (20) OrderId, OrderDate, TotalAmount
FROM sales.Orders
ORDER BY OrderDate DESC, OrderId DESC;

-- Page 2+: Pass the last row's OrderDate & OrderId from Page 1!
DECLARE @LastDate DATETIME2(3) = '2026-12-01T10:00:00.000';
DECLARE @LastId   INT          = 10542;

SELECT TOP (20) OrderId, OrderDate, TotalAmount
FROM sales.Orders
WHERE (OrderDate < @LastDate)
   OR (OrderDate = @LastDate AND OrderId < @LastId)
ORDER BY OrderDate DESC, OrderId DESC;
```

---

## 2. Safe Upserts (`UPDATE + INSERT` vs. `MERGE`)

### What Is an Upsert?
**"Update the row if `ExternalId` already exists; otherwise Insert a new row."**

### Why Is Naive `IF EXISTS (...) UPDATE ELSE INSERT` Buggy?
If two threads check `IF NOT EXISTS` at the exact same millisecond, **both** see 0 rows and **both** try to `INSERT`—crashing one with a `PRIMARY KEY / UNIQUE` violation!  
*(Even `MERGE` has known race conditions unless you explicitly add `WITH (HOLDLOCK)`!)*

### ✅ Best Practice: `UPDLOCK, HOLDLOCK` Pattern
```sql
CREATE OR ALTER PROCEDURE sales.usp_UpsertCustomer
    @Email    NVARCHAR(150),
    @FullName NVARCHAR(100)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRANSACTION;

    -- UPDLOCK + HOLDLOCK locks the key range so two sessions can't both INSERT!
    UPDATE sales.Customers WITH (UPDLOCK, HOLDLOCK)
    SET FullName = @FullName
    WHERE Email = @Email;

    IF @@ROWCOUNT = 0
    BEGIN
        INSERT INTO sales.Customers (FullName, Email)
        VALUES (@FullName, @Email);
    END;

    COMMIT TRANSACTION;
END;
GO
```

---

## 3. Daily Practice Exercise
Write a Stored Procedure `sales.usp_GetOrdersPage` supporting Keyset Pagination (`@LastOrderId INT = NULL`, `@PageSize INT = 10`) on `lab1.Orders`.
