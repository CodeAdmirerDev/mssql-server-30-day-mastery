# Day 30 — Final Mock Interview: Top 15 Senior SQL Server Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, TCS, Infosys, Wipro, Accenture, Cognizant, Capgemini, Deloitte

---

### 1. What is SARGability, and give 3 examples of how developers accidentally break it?
* **Answer:** SARGable means SQL Server can perform an **Index Seek**. Wrapping an indexed column in functions (`YEAR(OrderDate) = 2026`), math (`Price * 1.1 > 100`), or leading wildcards (`LIKE '%abc'`) forces an **Index/Table Scan**.

### 2. Why is `WITH (NOLOCK)` dangerous, and how does `RCSI` solve the same blocking problem safely?
* **Answer:** `NOLOCK` causes dirty reads, skipped rows, and duplicate rows on page splits. **`READ_COMMITTED_SNAPSHOT` (`RCSI`)** uses row versioning in `tempdb` so readers never block writers and always see 100% committed data.

### 3. Explain Clustered vs. Non-Clustered vs. Covering (`INCLUDE`) Indexes.
* **Answer:** Clustered Index *is* the physically sorted table (max 1). Non-Clustered is a separate lookup tree (up to 999). `INCLUDE` adds non-key columns at the leaf level to eliminate expensive **Key Lookups**.

### 4. What is Parameter Sniffing, and how does SQL Server 2022 mitigate it?
* **Answer:** Caching a plan based on the first parameter's skewed row estimate (e.g., 5 rows vs. 500,000 rows). Fixes: SQL 2022 **Parameter Sensitive Plan (PSP) Optimization**, `OPTION (RECOMPILE)`, or splitting into sub-procedures.

### 5. How do you find and delete duplicate rows while keeping the latest record?
* **Answer:** Use `ROW_NUMBER() OVER (PARTITION BY KeyCols ORDER BY UpdatedAt DESC, Id DESC)` inside a CTE, then `DELETE FROM CTE WHERE rn > 1`.

### 6. Why should Running Totals always specify `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`?
* **Answer:** Defaulting to `RANGE` can spill to `tempdb` on disk; `ROWS` executes fast in memory.

### 7. Compare `OFFSET/FETCH` vs. Keyset (Seek) Pagination at 50 million rows.
* **Answer:** `OFFSET 1000000` still scans and discards 1M rows. Keyset Pagination (`WHERE (OrderDate < @LastDate) OR (OrderDate = @LastDate AND OrderId < @LastId)`) seeks directly in $O(\log N)$.

### 8. Why are `SET NOCOUNT ON` and `SET XACT_ABORT ON` mandatory in Stored Procedures?
* **Answer:** `NOCOUNT ON` eliminates extra row-count network packets; `XACT_ABORT ON` guarantees automatic rollback on timeouts/runtime errors so transactions never stay open holding locks.

### 9. Explain `NOT EXISTS` vs. `NOT IN` when `NULL`s are present.
* **Answer:** Even one `NULL` in a `NOT IN` subquery turns the entire predicate to `UNKNOWN` and returns **0 rows**. `NOT EXISTS` is `NULL`-safe and short-circuits on the first match.

### 10. How do you prevent SQL Injection in Dynamic SQL?
* **Answer:** Pass values as typed parameters to **`sp_executesql`**, and wrap object/column identifiers with **`QUOTENAME()`** validated against `sys.tables`/`sys.columns`.

### 11. Compare Inline TVFs (`iTVF`) vs. Multi-Statement TVFs (`MSTVF`) vs. Scalar UDFs.
* **Answer:** `iTVF`s are inlined into the caller's execution plan (fastest!). `MSTVF`s suffer from bad cardinality estimates. Scalar UDFs historically caused RBAR (row-by-row) execution.

### 12. How do you safely perform a high-concurrency Upsert without `MERGE` race conditions?
* **Answer:** Inside a transaction, run `UPDATE Table WITH (UPDLOCK, HOLDLOCK) SET ... WHERE Key = @Key; IF @@ROWCOUNT = 0 INSERT ...`.

### 13. When do you use `REORGANIZE` vs. `REBUILD` for fragmented indexes?
* **Answer:** `5%–30%` fragmentation → `REORGANIZE` (online, lightweight); `> 30%` → `REBUILD` (recreates B-tree and updates statistics).

### 14. Explain `FULL` Recovery Model vs. `SIMPLE`, and the 3 backup types.
* **Answer:** `SIMPLE` truncates logs automatically (no point-in-time restore). `FULL` keeps logs until **Transaction Log Backups** run, enabling Point-in-Time recovery alongside `FULL` and `DIFFERENTIAL` backups.

### 15. How do **Temporal Tables** and **Row-Level Security (RLS)** work together for enterprise SaaS?
* **Answer:** **Temporal Tables** provide automatic engine-level `UPDATE`/`DELETE` audit history (`FOR SYSTEM_TIME AS OF`), while **RLS** enforces multi-tenant row isolation (`SESSION_CONTEXT`) inside SQL Server itself regardless of app bugs.
