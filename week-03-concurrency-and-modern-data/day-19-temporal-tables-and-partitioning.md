# Day 19 — System-Versioned Temporal Tables & Partitioning Basics

> **Goal:** Get automatic "Time-Travel" audit history on any table without writing custom Triggers, and understand how **Table Partitioning** manages billion-row tables.

---

## 1. System-Versioned Temporal Tables (Automatic Audit & Time-Travel)

### What Is a Temporal Table? (Plain English)
A **Temporal Table** automatically keeps a complete history of **every `UPDATE` and `DELETE`** in a companion **History Table**.
* Your main table always stays fast and small (only current rows).
* Whenever a row is updated or deleted, SQL Server automatically copies the old version into the History Table with `ValidFrom` and `ValidTo` UTC timestamps!

### Why Is It Required?
* **Compliance & Auditing:** *"Who changed this employee's salary, and what was it on March 15, 2026?"*
* **Accidental Delete Recovery:** Recover a deleted row in seconds without restoring a 500 GB database backup!
* **Zero Trigger Code:** Built into the SQL Server engine (faster and cleaner than Day 13 Triggers).

### Best Example
```sql
CREATE TABLE hr.EmployeeSalaries
(
    EmployeeId INT            NOT NULL CONSTRAINT PK_EmpSalaries PRIMARY KEY,
    BaseSalary DECIMAL(18, 2) NOT NULL,
    ValidFrom  DATETIME2 GENERATED ALWAYS AS ROW START NOT NULL,
    ValidTo    DATETIME2 GENERATED ALWAYS AS ROW END   NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = hr.EmployeeSalariesHistory));
GO

-- Insert & update
INSERT INTO hr.EmployeeSalaries (EmployeeId, BaseSalary) VALUES (1, 80000);
UPDATE hr.EmployeeSalaries SET BaseSalary = 95000 WHERE EmployeeId = 1;

-- 1. Normal query returns ONLY current value (95,000)
SELECT * FROM hr.EmployeeSalaries WHERE EmployeeId = 1;

-- 2. Full audit history (both 80,000 and 95,000 with exact UTC timestamps!)
SELECT * FROM hr.EmployeeSalaries
FOR SYSTEM_TIME ALL
WHERE EmployeeId = 1
ORDER BY ValidFrom DESC;

-- 3. Time-travel to an exact timestamp!
SELECT * FROM hr.EmployeeSalaries
FOR SYSTEM_TIME AS OF '2026-12-08T08:00:00';
```

---

## 2. Table Partitioning Basics (For 100M+ Row Tables)

* **What it is:** Splits one giant logical table (e.g., `AuditLogs` with 500M rows) into separate physical partitions by date range (e.g., 1 partition per month) using a **Partition Function** and **Partition Scheme**.
* **Why it's useful:** Not primarily for query speed (indexes do that), but for **fast data archival/deletion (`SWITCH`)**: dropping an entire 50-million-row old month takes **milliseconds** as a metadata `SWITCH` instead of a 2-hour `DELETE` that fills the transaction log!

---

## 3. Daily Practice Exercise
Create `hr.EmployeeSalaries` as a Temporal Table, insert a row, update it twice, delete it, and then query `FOR SYSTEM_TIME ALL` to see the complete lifecycle!
