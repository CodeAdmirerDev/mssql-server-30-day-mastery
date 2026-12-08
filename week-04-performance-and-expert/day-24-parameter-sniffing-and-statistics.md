# Day 24 — Parameter Sniffing, Statistics & SQL 2022 PSP Optimization

> **Goal:** Understand **why** a Stored Procedure that was fast yesterday suddenly takes 45 seconds today (**Parameter Sniffing**), how **Statistics** guide the Query Optimizer, and how SQL Server 2022 fixes it automatically.

---

## 1. What Are Statistics?
**Statistics** are lightweight histograms SQL Server keeps on column values (e.g., *"99% of rows have `Country = 'India'`, only 0.1% have `Country = 'Iceland'`"*). The Query Optimizer uses Statistics to estimate **how many rows** a query will return before picking Nested Loops vs. Hash Join.
* If Statistics are stale (after bulk-loading 1 million rows), the Optimizer picks terrible plans! (`UPDATE STATISTICS dbo.Orders;` fixes stale stats.)

---

## 2. What Is Parameter Sniffing? (Plain English)

1. At 9:00 AM, User A calls `EXEC usp_GetOrders @Country = 'Iceland'` (only **5 rows**).
2. SQL Server "sniffs" `'Iceland'`, builds a **Nested Loops** plan (perfect for 5 rows!), and caches it in the **Plan Cache**.
3. At 9:05 AM, User B calls `EXEC usp_GetOrders @Country = 'India'` (**500,000 rows**!).
4. SQL Server reuses the cached Nested Loops plan—performing **500,000 Key Lookups** and taking 45 seconds instead of 0.3 seconds with a Hash/Scan plan!

### How Senior Engineers Fix Parameter Sniffing
1. **SQL Server 2022+ Parameter Sensitive Plan (PSP) Optimization:** Automatically caches *multiple* plans for skewed parameters (enabled by default in Compatibility Level `160`!).
2. **`OPTION (RECOMPILE)`:** Forces SQL Server to build a fresh plan for each call—great for dynamic search procs run a few times per minute (avoid on procs called 10,000 times/sec due to CPU!).
3. **Separate Sub-Procedures:** `IF @Country = 'India' EXEC usp_GetOrders_Large ELSE EXEC usp_GetOrders_Small`.

---

## 3. Daily Practice Exercise
Check your database's compatibility level (`SELECT name, compatibility_level FROM sys.databases;`) and inspect `sys.stats` for `lab1.Orders`.
