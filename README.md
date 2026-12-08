# MS SQL Server: 30-Day Mastery (Basic to Expert)

A structured, **30-day end-to-end Microsoft SQL Server (2019 / 2022 / 2025)** study plan and hands-on T-SQL guide—taking you from **zero SQL knowledge** to **Senior Database Developer & Performance Tuning Expert**.

> **How to use this repo:** Spend **45–60 minutes per day** reading the day's guide, running the T-SQL examples in **SSMS** or **Azure Data Studio / VS Code**, and solving the daily practice exercise.

---

## 30-Day Study Plan

### Week 1: Foundations, Relational Modeling & Core T-SQL ✅ *Available Now*
* **[Day 01 — SQL Server Architecture, SSMS, Databases & Schemas](./week-01-foundations/day-01-architecture-and-setup.md)**
* **[Day 02 — Data Types, Constraints & Normalization (1NF–3NF)](./week-01-foundations/day-02-datatypes-constraints-normalization.md)**
* **[Day 03 — `SELECT`, Filtering, Sorting, `TOP`, `DISTINCT` & `NULL` Traps](./week-01-foundations/day-03-select-filtering-sorting-nulls.md)**
* **[Day 04 — Joins Deep Dive & Set Operators (`UNION`, `INTERSECT`, `EXCEPT`)](./week-01-foundations/day-04-joins-and-set-operators.md)**
* **[Day 05 — Aggregations (`GROUP BY`, `HAVING`) & String/Date Functions](./week-01-foundations/day-05-aggregations-and-builtin-functions.md)**
* **[Day 06 — Subqueries, `EXISTS` vs. `IN` & `CROSS / OUTER APPLY`](./week-01-foundations/day-06-subqueries-and-apply.md)**
* **[Day 07 — Week 1 Hands-On Lab & Top 10 Interview Questions](./week-01-foundations/day-07-week1-lab-and-interview-qa.md)**

---

### Week 2: Intermediate T-SQL, Window Functions & Programmability *(Coming Next)*
* **Day 08** — Common Table Expressions (CTEs) & Recursive CTEs (Org Charts & Calendars)
* **Day 09** — Window Functions Part 1: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE()` & Deduplication
* **Day 10** — Window Functions Part 2: Running Totals (`ROWS` vs. `RANGE`), `LAG()`, `LEAD()`, `FIRST_VALUE()`
* **Day 11** — Views, Indexed Views (`WITH SCHEMABINDING`) & Functions (Scalar vs. Inline TVF vs. MSTVF)
* **Day 12** — Stored Procedures Deep Dive (`INPUT/OUTPUT`, `SET NOCOUNT ON`, Table-Valued Parameters)
* **Day 13** — Triggers (`AFTER`, `INSTEAD OF`, `inserted`/`deleted`) & Anti-Patterns
* **Day 14** — Week 2 Hands-On Lab & Top 10 Interview Questions

---

### Week 3: Transactions, Concurrency, Modern Data & Dynamic SQL *(Planned)*
* **Day 15** — Transactions (`ACID`, `XACT_ABORT ON`, `TRY...CATCH`, `THROW`, `XACT_STATE()`)
* **Day 16** — Locking, Blocking, Isolation Levels (`RCSI` vs. `NOLOCK` Traps) & Deadlocks
* **Day 17** — Pagination (`OFFSET/FETCH` vs. Keyset Seek) & Safe Upserts (`UPDLOCK, HOLDLOCK` vs. `MERGE`)
* **Day 18** — JSON in SQL Server (`OPENJSON`, `JSON_VALUE`, `FOR JSON PATH`) & XML Basics
* **Day 19** — System-Versioned Temporal Tables (Time-Travel Auditing) & Table Partitioning
* **Day 20** — Safe Dynamic SQL (`sp_executesql`, `QUOTENAME()`, SQL Injection Prevention)
* **Day 21** — Week 3 Hands-On Lab & Top 10 Interview Questions

---

### Week 4: Performance Tuning, SQL 2022/2025, Security & Capstone *(Planned)*
* **Day 22** — B-Tree Internals: Clustered vs. Non-Clustered, Covering (`INCLUDE`) & Filtered Indexes
* **Day 23** — SARGability & Reading Execution Plans (Seek vs. Scan, Key Lookup, Join Operators)
* **Day 24** — Parameter Sniffing, Statistics, Plan Cache & SQL Server 2022 PSP Optimization
* **Day 25** — Query Store, Live Blocking DMVs & Index Maintenance (`REORGANIZE` vs. `REBUILD`)
* **Day 26** — Modern SQL Server 2022/2025 (`GENERATE_SERIES`, `DATE_BUCKET`, `GREATEST`/`LEAST`, `WINDOW`)
* **Day 27** — Security: Logins vs. Users, Dynamic Data Masking (DDM), Row-Level Security (RLS) & TDE
* **Day 28** — Backup/Restore, High Availability (Always On AGs) & Azure SQL Basics
* **Day 29** — Capstone Project: End-to-End High-Scale Order & Audit Backend
* **Day 30** — Final Mock Interview: Top 15 Senior / MAANG & Top Indian MNC Questions
