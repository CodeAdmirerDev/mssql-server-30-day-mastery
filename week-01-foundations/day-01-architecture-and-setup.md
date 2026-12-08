# Day 01 — SQL Server Architecture, SSMS, Databases & Schemas

> **Welcome to Day 1!** You don't need any prior database experience to start here. By the end of today, you will understand **what SQL Server actually is**, **how it stores and processes your data**, and **how to organize your first database cleanly**.

---

## 1. What Is a Database & What Is SQL Server?

Imagine you run an online store. If you save customer orders in an Excel spreadsheet:
* It works fine for 500 rows.
* At 500,000 rows, Excel freezes.
* If two employees edit the file at the same time, someone's changes get overwritten.
* Anyone who opens the file can accidentally delete all prices.

**Microsoft SQL Server** is an enterprise **RDBMS (Relational Database Management System)** that solves all of those problems. It stores data in structured **Tables** (like Excel sheets, but strictly typed and linked together), handles thousands of users at the same time safely, and scales to billions of rows.

To talk to SQL Server, you write **T-SQL (Transact-SQL)**—a human-readable language for asking questions (`SELECT`), adding data (`INSERT`), changing data (`UPDATE`), and building rules.

---

## 2. How SQL Server Works Under the Hood (Simple Analogy)

When you click **Execute** on a query in SSMS (SQL Server Management Studio), 3 things happen behind the scenes:

```text
Your Query ("Show me orders over $100")
   │
   ▼
1. Query Optimizer (The Brain)
   └── Figures out the fastest way to find the data (like GPS picking the shortest route).
   │
   ▼
2. Buffer Pool (RAM / Memory)
   └── Checks if the data is already cached in fast memory so it doesn't have to read slow disk!
   │
   ▼
3. Database Engine & Files (Disk)
   ├── .mdf (Primary Data File)  --> Where your actual tables and rows live permanently.
   └── .ldf (Transaction Log)    --> A "black box" recorder of every change (allows Undo/Rollback & crash recovery!).
```

### The 4 Built-In System Databases
When you install SQL Server, you'll see 4 folders under **System Databases**. Never delete them!

| System Database | Plain-English Purpose |
| :--- | :--- |
| **`master`** | The "control center." Knows every database, login, and server setting on your SQL Server instance. |
| **`model`** | The "blueprint." Whenever you create a new database, SQL Server copies `model` as the starting template. |
| **`msdb`** | The "scheduler." Stores automated jobs (like nightly backups) and backup history. |
| **`tempdb`** | The "scratchpad." A temporary workspace SQL Server uses for sorting, large joins, and `#TempTables`. **It is wiped and recreated fresh every time SQL Server restarts.** |

---

## 3. Databases vs. Schemas vs. Tables

Beginners often get confused by these three terms. Think of a **Filing Cabinet**:
* **SQL Server Instance** = The **Room**
* **Database** = A **Filing Cabinet** (`LearningDB`)
* **Schema** = A **Drawer** inside that cabinet (`hr`, `sales`, `dbo`)
* **Table** = A **Folder** inside that drawer (`Employees`, `Orders`)

```sql
-- Step 1: Create your own practice Database
CREATE DATABASE LearningDB;
GO  -- "GO" tells SSMS to finish this batch before running the next command

-- Step 2: Switch your active connection into LearningDB
USE LearningDB;
GO

-- Step 3: Create clean Schemas (drawers) to organize your tables
-- Note: "dbo" (Database Owner) is the default schema if you don't create your own.
CREATE SCHEMA hr;
GO
CREATE SCHEMA sales;
GO
```

### Why Use Schemas (`hr.Employees`) Instead of Putting Everything in `dbo`?
1. **Organization:** In a real company with 200 tables, `hr.Employees` and `sales.Orders` are immediately clear.
2. **Security:** You can grant the HR team access to the `hr` schema without letting them touch `sales`.
3. **Speed:** Always write the schema name (`hr.Employees`, not just `Employees`) so SQL Server jumps straight to the right object without searching.

---

## 4. Daily Practice Exercise (10 Minutes)

1. Open **SSMS** (SQL Server Management Studio) or **VS Code (MSSQL extension)** and connect to your SQL Server instance.
2. Run these two commands to see your SQL Server version and current database:
   ```sql
   SELECT @@VERSION AS SqlVersion;
   SELECT DB_NAME() AS CurrentDatabase;
   ```
3. Run the `CREATE DATABASE LearningDB;` and `CREATE SCHEMA` script above.
4. Refresh **Databases** in Object Explorer and expand `LearningDB → Security → Schemas` to see your new `hr` and `sales` drawers!

---

## 5. Quick Self-Check
* **Q1:** Which system database is wiped clean every time SQL Server restarts?
  * *Answer:* `tempdb`.
* **Q2:** What is the purpose of the `GO` keyword in SSMS?
  * *Answer:* It is a batch separator telling SSMS/tools to send the commands above `GO` to SQL Server before moving to the next batch.
