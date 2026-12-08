# Day 25 — Query Store, Live Blocking DMVs & Index Maintenance

> **Goal:** Monitor SQL Server like a pro DBA/Developer—find who is blocking whom right now, identify the Top 10 slowest queries over the last 24 hours using **Query Store**, and maintain fragmented indexes safely.

---

## 1. Query Store (Your Database’s Flight Recorder)

* **What it is:** Built-in telemetry (ON by default in SQL Server 2022+ & Azure SQL) that records every query's execution plans, CPU, duration, and reads over time—surviving server restarts!
* **Why it's required:** Even if a query ran slowly at 2:00 AM last night, Query Store lets you see the exact plan regression and even **Force** the old fast plan with 1 click!

```sql
-- Top 10 slowest queries in the last 24 hours via Query Store
SELECT TOP (10)
    q.query_id,
    OBJECT_NAME(q.object_id) AS ObjectName,
    qt.query_sql_text,
    SUM(rs.count_executions) AS Executions,
    CAST(AVG(rs.avg_duration) / 1000.0 AS DECIMAL(18,2)) AS AvgDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan AS p ON q.query_id = p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id = rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS rsi ON rs.runtime_stats_interval_id = rsi.runtime_stats_interval_id
WHERE rsi.start_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY q.query_id, q.object_id, qt.query_sql_text
ORDER BY AVG(rs.avg_duration) * SUM(rs.count_executions) DESC;
```

---

## 2. Live Blocking Triage (`sys.dm_exec_requests`)
When users say *"The app is frozen right now!"*, run this immediately:
```sql
SELECT
    r.session_id,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time / 1000.0 AS WaitSec,
    st.text AS RunningSql
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS st
WHERE r.session_id <> @@SPID
ORDER BY r.wait_time DESC;
```

---

## 3. Index Maintenance: `REORGANIZE` vs. `REBUILD`
* **`5% – 30%` Fragmentation:** **`ALTER INDEX ... REORGANIZE`** (always online, lightweight defrag).
* **`> 30%` Fragmentation:** **`ALTER INDEX ... REBUILD WITH (ONLINE = ON)`** (recreates the B-tree & updates statistics; `ONLINE = ON` requires Enterprise/Azure SQL).

---

## 4. Daily Practice Exercise
Run the live `sys.dm_exec_requests` DMV and check `sys.database_query_store_options` on `LearningDB`.
