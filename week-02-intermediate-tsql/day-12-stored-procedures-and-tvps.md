# Day 12 — Stored Procedures Deep Dive & Table-Valued Parameters (TVPs)

> **Goal:** Learn **what** Stored Procedures are, **why** enterprise apps rely on them for security and performance, and **how** to pass entire tables of rows in 1 call using **Table-Valued Parameters (TVPs)**.

---

## 1. What Is a Stored Procedure & Why Is It Required?

### What Is It? (Plain English)
A **Stored Procedure (SP)** is a saved, pre-compiled block of T-SQL code stored inside the database (like a reusable backend function/method). Instead of sending raw SQL strings from C#/Node/Python over the network, your app just calls `EXEC sales.usp_CreateOrder ...`.

### Why Are Stored Procedures Required?
1. **Plan Reuse & Speed:** SQL Server caches the Execution Plan for an SP.
2. **Security (Least Privilege):** You can grant an app permission to `EXEC usp_CreateOrder` *without* giving it direct `DELETE` or `UPDATE` access to underlying tables!
3. **Reduced Network Traffic:** Multiple SQL statements execute on the server in **1 network round-trip**.

---

## 2. Production Stored Procedure Best Practices

1. **`CREATE OR ALTER PROCEDURE`** (SQL 2016+): Updates an existing SP without dropping its permissions!
2. **Never prefix with `sp_`**: `sp_` is reserved for Microsoft's system procedures in `master`—SQL Server wastes time checking `master` first! Use `usp_` (User Stored Procedure).
3. **Always add `SET NOCOUNT ON;`**: Stops SQL Server from sending extra `"1 row affected"` messages over the network for every `INSERT`/`UPDATE`.

### Example: Input, Optional & Output Parameters
```sql
CREATE OR ALTER PROCEDURE hr.usp_GetEmployeesByDept
    @DepartmentId INT = NULL,        -- Optional parameter (defaults to NULL = return all)
    @TotalFound   INT OUTPUT         -- Output parameter returns a scalar back to caller
AS
BEGIN
    SET NOCOUNT ON;

    SELECT EmployeeId, FullName, Salary
    FROM hr.Employees
    WHERE (@DepartmentId IS NULL OR DepartmentId = @DepartmentId)
      AND IsActive = 1;

    SET @TotalFound = @@ROWCOUNT;    -- Capture how many rows the SELECT returned
END;
GO

-- How to execute it:
DECLARE @Count INT;
EXEC hr.usp_GetEmployeesByDept @DepartmentId = 1, @TotalFound = @Count OUTPUT;
SELECT @Count AS EmployeesReturned;
```

---

## 3. Table-Valued Parameters (TVPs): Passing 1,000 Rows in 1 Call

### What Is a TVP & Why Is It Required?
Imagine a user clicks **Place Order** with 50 shopping cart items.
* ❌ *Bad:* Calling `usp_InsertOrderItem` 50 separate times in a C# `foreach` loop (50 network round-trips!).
* ✅ *Good:* Define a **User-Defined Table Type** once, and pass all 50 items into **1 Stored Procedure call** as a `READONLY` Table-Valued Parameter!

```sql
-- Step 1: Create the Table Type (once)
CREATE TYPE sales.OrderLineType AS TABLE
(
    ProductId INT NOT NULL,
    Quantity  INT NOT NULL,
    UnitPrice DECIMAL(18, 2) NOT NULL
);
GO

-- Step 2: Accept it in your Stored Procedure (MUST be marked READONLY!)
CREATE OR ALTER PROCEDURE sales.usp_AddOrderLines
    @OrderId INT,
    @Lines   sales.OrderLineType READONLY
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO sales.OrderLines (OrderId, ProductId, Quantity, UnitPrice)
    SELECT @OrderId, ProductId, Quantity, UnitPrice
    FROM @Lines;
END;
GO
```

---

## 4. Daily Practice Exercise
1. Create `hr.usp_GiveRaise` taking `@EmployeeId INT` and `@PercentIncrease DECIMAL(5,2)`, updating the employee's `Salary` and returning the new salary via an `OUTPUT` parameter.
2. Create a `TVP` type and test passing 3 rows into a Stored Procedure using `DECLARE @MyLines sales.OrderLineType; INSERT INTO @MyLines VALUES ...;`.
