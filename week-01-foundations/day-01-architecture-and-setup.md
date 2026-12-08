# Day 01 — SQL Server Architecture, SSMS, Databases & Schemas

> **Goal:** Understand how Microsoft SQL Server is organized internally, how a query travels from your editor to disk and back, and how to organize objects cleanly using **Databases** and **Schemas**.

---

## 1. What Is Microsoft SQL Server?
Microsoft SQL Server is an enterprise **Relational Database Management System (RDBMS)** that uses **T-SQL (Transact-SQL)**—Microsoft's extension of ANSI SQL with procedural programming (`IF/ELSE`, `TRY/CATCH`, variables, stored procedures).

### Key Components You Should Know
1. **Database Engine:** Stores, indexes, and secures your data (`mdf` primary data file + `ldf` transaction log file).
2. **Buffer Pool (RAM):** SQL Server caches data pages (8 KB each) in memory so repeated reads don't hit slow disk!
3. **Query Optimizer:** Converts your declarative SQL (`SELECT ...`) into the fastest **Execution Plan**.
4. **System Databases (Built-in):**
   * **`master`:** Instance-level metadata (logins, linked servers, database list).
   * **`model`:** Template used whenever you run `CREATE DATABASE`.
   * **`msdb`:** SQL Server Agent jobs, alerts, backup history.
   * **`tempdb`:** Shared workspace for `#TempTables`, sorting, hashing, and row-versioning (`RCSI`). *Recreated fresh on every SQL Server restart!*

---

## 2. Databases & Schemas (Logical Organization)

Think of a **Database** as a project container, and a **Schema** as a folder/namespace inside it (default schema is `dbo`).

```sql
-- Create a dedicated practice database
CREATE DATABASE LearningDB;
GO

USE LearningDB;
GO

-- Organize tables into clean schemas instead of dumping everything into dbo!
CREATE SCHEMA hr;
GO
CREATE SCHEMA sales;
GO
```

> 💡 **Best Practice:** Always qualify table names with their schema (`hr.Employees`, `sales.Orders`). It prevents SQL Server from wasting time checking the caller's default schema first before `dbo`.

---

## 3. Daily Practice Exercise (10 Minutes)
1. Open **SSMS** (or **Azure Data Studio / VS Code MSSQL Extension**).
2. Run `SELECT @@VERSION;` and `SELECT DB_NAME() AS CurrentDB;` to verify your connection.
3. Create `LearningDB` and schemas `hr` and `sales`.
