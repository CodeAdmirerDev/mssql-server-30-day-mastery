# Day 21 — Week 3 Hands-On Lab & Top 10 Interview Questions

---

## Part 1: Week 3 Hands-On Lab (30 Minutes)

Build an **Order Ingestion Procedure** combining Transactions, JSON shredding, and Safe Upsert:

1. Create a Temporal Table `lab3.Inventory (ProductId INT PRIMARY KEY, ProductName NVARCHAR(100), Stock INT CHECK (Stock >= 0), ValidFrom/ValidTo)`.
2. Write a Stored Procedure `lab3.usp_ProcessRestockJson (@JsonPayload NVARCHAR(MAX))` that:
   * Uses `SET NOCOUNT ON; SET XACT_ABORT ON;` + `TRY...CATCH` + `THROW;`
   * Validates `ISJSON(@JsonPayload) = 1`
   * Shreds `@JsonPayload` (`[{"productId": 1, "name": "Laptop", "addStock": 5}, ...]`) using `OPENJSON() WITH (...)`
   * Inside `BEGIN TRANSACTION`, updates existing products (`Stock = Stock + addStock`) or inserts new ones (`UPDLOCK, HOLDLOCK` / `MERGE WITH (HOLDLOCK)`).
3. Query `lab3.Inventory FOR SYSTEM_TIME ALL` afterward to verify the automatic audit history!

---

## Part 2: Week 3 Top 10 Interview Questions (MAANG & Top MNCs)

1. **What does `SET XACT_ABORT ON` do, and why should you combine it with `TRY...CATCH` and `XACT_STATE()`?**
   * *Answer:* `XACT_ABORT ON` forces automatic rollback on *any* runtime error or client timeout, preventing zombie open transactions. Checking `IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;` in `CATCH` safely cleans up whether the transaction is committable (`1`) or doomed (`-1`).
2. **Why is `THROW;` preferred over `RAISERROR` in modern SQL Server?**
   * *Answer:* `THROW;` preserves the original error number, severity, and exact failing line number, and respects `XACT_ABORT`.
3. **Explain the difference between Blocking and a Deadlock. How does SQL Server resolve a Deadlock?**
   * *Answer:* Blocking is one session waiting for another's lock to release. A Deadlock is a circular wait (`A` waits for `B`, `B` waits for `A`). SQL Server detects it, kills the session with lower rollback cost (Error `1205`), and lets the other proceed.
4. **Why is `WITH (NOLOCK)` dangerous in production, and what is the modern alternative?**
   * *Answer:* `NOLOCK` (`READ UNCOMMITTED`) causes dirty reads, missing rows, and duplicate rows on page splits. Enable **`READ_COMMITTED_SNAPSHOT` (`RCSI`)** at the database level so readers use `tempdb` row versions with zero blocking and 100% committed data.
5. **Compare `OFFSET/FETCH` vs. Keyset (Seek) Pagination.**
   * *Answer:* `OFFSET 1000000` still scans and discards 1M rows. Keyset Pagination (`WHERE Id > @LastId`) seeks straight to the next page in $O(\log N)$ time.
6. **Why is naive `IF EXISTS (...) UPDATE ELSE INSERT` unsafe under concurrency, and how do you fix it?**
   * *Answer:* Two concurrent threads can both see `NOT EXISTS` and both try to `INSERT`, causing a PK/Unique violation. Fix with `UPDATE ... WITH (UPDLOCK, HOLDLOCK)` inside a transaction followed by `IF @@ROWCOUNT = 0 INSERT`.
7. **How do you shred a JSON array into SQL Server rows in one set-based query?**
   * *Answer:* Use `OPENJSON(@json, '$.path') WITH (Col1 INT '$.col1', ...)` after validating `ISJSON(@json) = 1`.
8. **What is a System-Versioned Temporal Table, and when is it better than a Trigger?**
   * *Answer:* A built-in SQL Server table that automatically versions all `UPDATE`/`DELETE` history into a companion History Table (`FOR SYSTEM_TIME AS OF / ALL`)—zero trigger maintenance and better performance.
9. **How do you prevent SQL Injection in Dynamic SQL?**
   * *Answer:* Use **`sp_executesql`** with strongly typed parameters for values, and **`QUOTENAME()`** + `sys.tables`/`sys.columns` validation for object identifiers.
10. **What is the primary benefit of Table Partitioning (`SWITCH`) on billion-row tables?**
    * *Answer:* Instant metadata-only loading and archiving/purging (`ALTER TABLE ... SWITCH PARTITION`) in milliseconds without massive `DELETE` transaction log bloat.
