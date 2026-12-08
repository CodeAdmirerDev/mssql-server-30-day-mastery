# Day 15 — Transactions & Error Handling (`TRY...CATCH`, `XACT_ABORT`, `THROW`)

> **Goal:** Make sure your database updates are **all-or-nothing**. Learn **what** ACID transactions are, **why** `SET XACT_ABORT ON` prevents "zombie locks," and **how** to handle errors cleanly with `TRY...CATCH` and `THROW`.

---

## 1. What Is a Transaction & Why Is It Required?

### What Is It? (Plain English)
A **Transaction** groups multiple SQL statements (`UPDATE`, `INSERT`, `DELETE`) into **one single indivisible unit of work**. Either **every** step succeeds (`COMMIT`), or **every** step is undone (`ROLLBACK`) as if nothing ever happened.

### Why Is It Required? (The Bank Transfer Problem)
Suppose Alice transfers ₹5,000 to Bob:
1. `UPDATE Accounts SET Balance = Balance - 5000 WHERE Name = 'Alice';` ✅ Succeeds
2. `UPDATE Accounts SET Balance = Balance + 5000 WHERE Name = 'Bob';` ❌ **Crashes!** (Power loss or constraint error!)

Without a Transaction, Alice lost ₹5,000 and Bob never got it! With a Transaction (`BEGIN TRANSACTION` ... `COMMIT` / `ROLLBACK`), Step 1 is automatically undone so money never disappears.

### ACID Properties in Plain English
* **A — Atomicity:** All or nothing.
* **C — Consistency:** Constraints (`CHECK`, `FK`) are never left broken.
* **I — Isolation:** Two simultaneous users don't corrupt each other's intermediate steps.
* **D — Durability:** Once `COMMIT` succeeds, it's saved permanently in the `.ldf` log even if the server loses power 1 second later.

---

## 2. `SET XACT_ABORT ON` + `TRY...CATCH` + `THROW`

### Why Is `SET XACT_ABORT ON` Required?
By default (`XACT_ABORT OFF`), if a client app times out mid-transaction or hits certain errors, SQL Server may leave the transaction **open**, holding locks and blocking all other users!
**`SET XACT_ABORT ON`** tells SQL Server: *"If ANY error or timeout occurs, automatically mark the transaction uncommittable and roll back."*

### `THROW;` vs. Legacy `RAISERROR`
* **`THROW;`** (SQL 2012+): Re-throws the exact original error number, line number, and message cleanly. Always prefer `THROW;` over legacy `RAISERROR`.

### Best Example: Production Bank Transfer Procedure
```sql
CREATE OR ALTER PROCEDURE dbo.usp_TransferFunds
    @FromAccountId INT,
    @ToAccountId   INT,
    @Amount        DECIMAL(18, 2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON; -- Mandatory: prevents zombie open transactions!

    IF @Amount <= 0
        THROW 50001, 'Amount must be greater than zero.', 1;

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE dbo.Accounts
        SET Balance = Balance - @Amount
        WHERE AccountId = @FromAccountId AND Balance >= @Amount;

        IF @@ROWCOUNT = 0
            THROW 50002, 'Insufficient balance or source account missing.', 1;

        UPDATE dbo.Accounts
        SET Balance = Balance + @Amount
        WHERE AccountId = @ToAccountId;

        IF @@ROWCOUNT = 0
            THROW 50003, 'Destination account missing.', 1;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        -- XACT_STATE(): 1 = committable, -1 = doomed (must rollback), 0 = no active tx
        IF XACT_STATE() <> 0
            ROLLBACK TRANSACTION;

        THROW; -- Re-throw original error to caller
    END CATCH
END;
GO
```

---

## 3. Daily Practice Exercise
1. Create a `dbo.Accounts` table (`AccountId`, `OwnerName`, `Balance CHECK (Balance >= 0)`).
2. Run `usp_TransferFunds` with a valid transfer, then test with an invalid `@ToAccountId = 999` and verify the sender's balance **rolled back** cleanly!
