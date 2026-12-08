# Day 20 — Safe Dynamic SQL (`sp_executesql` & `QUOTENAME`)

> **Goal:** Learn **when** Dynamic SQL is genuinely needed, **how** SQL Injection attacks destroy naive string-concatenated queries, and **how** to write 100% safe Dynamic SQL.

---

## 1. What Is Dynamic SQL & Why Is It Required?

### What Is It?
**Dynamic SQL** means building a SQL query string inside a variable (`@sql`) and executing it at runtime.
### When Do You Need It?
1. Searching across dynamic table or column names (`sys.tables`).
2. Building an optional **multi-filter search screen** where users might fill in 1 of 10 optional search boxes (combined with `OPTION (RECOMPILE)`).

---

## 2. The Danger: SQL Injection (`EXEC(@sql)` vs. `sp_executesql`)

### ❌ Vulnerable Code (Never Do This!)
```sql
-- ❌ CRITICAL SECURITY VULNERABILITY!
DECLARE @SearchName NVARCHAR(100) = N''; DROP TABLE hr.Employees; --';
DECLARE @sql NVARCHAR(MAX) = N'SELECT * FROM hr.Employees WHERE FullName = ''' + @SearchName + N'''';
EXEC(@sql); -- Executes DROP TABLE hr.Employees!!
```

### ✅ The Two Golden Rules of Safe Dynamic SQL
1. **Values → `sp_executesql` Parameters:** Never concatenate user values into `@sql`! Pass them as strongly typed parameters (`@NameParam NVARCHAR(100)`) so SQL Server treats them purely as data, never executable code—*and* caches the Execution Plan!
2. **Table / Column Names → `QUOTENAME()` + Allowlist:** Parameters can't hold table/column names. Wrap identifiers in **`QUOTENAME()`** (which safely brackets `[MyTable]` and escapes `]`), and validate against `sys.tables` / `sys.columns`!

### Best Example: Safe Dynamic Search Across Tables
```sql
DECLARE @TableName  SYSNAME       = N'Employees';
DECLARE @SchemaName SYSNAME       = N'hr';
DECLARE @NameFilter NVARCHAR(100) = N'A%';

-- 1. Validate object actually exists in sys.tables!
IF NOT EXISTS (
    SELECT 1 FROM sys.tables t
    WHERE t.name = @TableName AND SCHEMA_NAME(t.schema_id) = @SchemaName
)
    THROW 50020, 'Invalid table name.', 1;

-- 2. Safely quote identifiers with QUOTENAME() and parameterize values!
DECLARE @sql NVARCHAR(MAX) = N'
    SELECT TOP (20) *
    FROM ' + QUOTENAME(@SchemaName) + N'.' + QUOTENAME(@TableName) + N'
    WHERE FullName LIKE @Pattern;';

EXEC sys.sp_executesql
    @stmt    = @sql,
    @params  = N'@Pattern NVARCHAR(100)',
    @Pattern = @NameFilter;
```

---

## 3. Daily Practice Exercise
Write a Stored Procedure `dbo.usp_SearchTableCount(@SchemaName SYSNAME, @TableName SYSNAME)` that validates the table in `sys.tables`, uses `QUOTENAME()`, and returns `COUNT(*)` safely via `sp_executesql`.
