# Day 23 — SARGability & Reading Execution Plans

> **Goal:** Learn the #1 SQL tuning rule (**SARGability**) and how to read a **SQL Server Execution Plan** (`Ctrl + M` in SSMS) to spot Scans, Key Lookups, and expensive Joins.

---

## 1. What Is SARGability & Why Does It Matter?

### What Is It? (Plain English)
**SARGable** stands for **S**earch **ARG**ument **ABLE**. It means your `WHERE` clause is written cleanly enough for SQL Server to use an **Index Seek** (fast!) instead of an **Index/Table Scan** (slow!).

### ❌ How Beginners Accidentally Break Indexes
Whenever you **wrap an indexed column in a function or math**, SQL Server cannot use the sorted B-Tree—it has to compute that function on **every single row** in the table!

```sql
-- ❌ NON-SARGable (Index Scan — slow!):
SELECT OrderId, TotalAmount FROM sales.Orders WHERE YEAR(OrderDate) = 2026;
SELECT FullName FROM hr.Employees WHERE LEFT(FullName, 1) = 'A';
SELECT OrderId FROM sales.Orders WHERE TotalAmount * 1.18 > 1000;

-- ✅ SARGable (Index Seek — blazing fast!):
SELECT OrderId, TotalAmount FROM sales.Orders
WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01';

SELECT FullName FROM hr.Employees WHERE FullName LIKE N'A%';
SELECT OrderId FROM sales.Orders WHERE TotalAmount > 1000 / 1.18;
```

---

## 2. Reading Execution Plans (`Ctrl + M` in SSMS)

Press **`Ctrl + M`** (*Include Actual Execution Plan*) in SSMS and run a query—read the graphical plan **from Right to Left**:

| Operator Icon / Name | What It Means | Good or Bad? |
| :--- | :--- | :--- |
| **Index Seek** | Jumps directly to matching rows via B-Tree | ✅ **Great!** |
| **Index / Table Scan** | Reads every row in the index/table | ⚠️ Bad on large tables (check SARGability or missing index!) |
| **Key Lookup** | Extra hop back to Clustered Index for missing columns | ⚠️ Fix with `INCLUDE` Covering Index! |
| **Nested Loops Join** | For each outer row, seeks inner table | ✅ Best for **small** datasets |
| **Hash Match Join** | Builds an in-memory hash table | ✅ Best for **large unsorted** tables (watch `tempdb` spills!) |
| **Merge Join** | Zips two **already-sorted** inputs together | ✅ Fastest for large sorted tables |

---

## 3. Daily Practice Exercise
In SSMS, press `Ctrl + M`, run both `WHERE YEAR(OrderDate) = 2026` and `WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01'` on a table with an index on `OrderDate`, and compare the **Actual Execution Plans**!
