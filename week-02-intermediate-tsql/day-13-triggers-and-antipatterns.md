# Day 13 — Triggers (`AFTER`, `INSTEAD OF`) & Anti-Patterns

> **Goal:** Understand **what** Database Triggers are, **how** the special `inserted` and `deleted` virtual tables work, and **why** senior architects use Triggers sparingly.

---

## 1. What Is a Trigger?

### What Is It? (Plain English)
A **Trigger** is a special Stored Procedure that runs **automatically** whenever an `INSERT`, `UPDATE`, or `DELETE` happens on a table—even if someone edits the table manually in SSMS!

### The Two Types of DML Triggers
1. **`AFTER` Trigger (Most Common):** Runs **after** the `INSERT`/`UPDATE`/`DELETE` succeeds (and inside the same transaction—so if the Trigger calls `ROLLBACK`, the `INSERT` is undone too!).
   * *Use case:* Writing an audit log entry whenever someone changes a Salary.
2. **`INSTEAD OF` Trigger:** Intercepts and **replaces** the `INSERT`/`UPDATE`/`DELETE` with your custom logic.
   * *Use case:* Making a multi-table **View** updatable, or turning `DELETE` into a **Soft Delete** (`SET IsDeleted = 1`).

---

## 2. The Virtual `inserted` and `deleted` Tables

Inside a Trigger, SQL Server gives you two magical temporary tables holding the affected rows:

| DML Action | `inserted` Table | `deleted` Table |
| :--- | :--- | :--- |
| **`INSERT`** | Contains the **new rows** being inserted | Empty |
| **`DELETE`** | Empty | Contains the **old rows** being deleted |
| **`UPDATE`** | Contains the **new (after) values** | Contains the **old (before) values** |

### ⚠️ The #1 Beginner Trigger Bug: Assuming Only 1 Row Changed!
Beginners often write `SELECT @Id = EmployeeId FROM inserted;`, assuming only 1 row was updated. **WRONG!** If someone runs `UPDATE hr.Employees SET Salary = Salary * 1.10;` (1,000 rows!), `inserted` has **1,000 rows**—so your variable only captures 1 arbitrary row and silently skips 999!

**Always write set-based Trigger logic (`INSERT INTO AuditLog SELECT ... FROM inserted JOIN deleted`)!**

### Best Example: Set-Based Salary Audit Trigger
```sql
CREATE TABLE hr.SalaryAuditLog (
    AuditId    INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeId INT NOT NULL,
    OldSalary  DECIMAL(18,2) NOT NULL,
    NewSalary  DECIMAL(18,2) NOT NULL,
    ChangedAt  DATETIME2(3) NOT NULL DEFAULT (SYSUTCDATETIME()),
    ChangedBy  NVARCHAR(128) NOT NULL DEFAULT (SUSER_SNAME())
);
GO

CREATE OR ALTER TRIGGER hr.trg_Employees_SalaryAudit
ON hr.Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    -- Fast exit if Salary wasn't even in the UPDATE statement!
    IF NOT UPDATE(Salary) RETURN;

    -- Set-based insert handles 1 row OR 10,000 rows cleanly!
    INSERT INTO hr.SalaryAuditLog (EmployeeId, OldSalary, NewSalary)
    SELECT
        i.EmployeeId,
        d.Salary AS OldSalary,
        i.Salary AS NewSalary
    FROM inserted AS i
    INNER JOIN deleted AS d ON i.EmployeeId = d.EmployeeId
    WHERE i.Salary <> d.Salary;
END;
GO
```

---

## 3. Why Senior Engineers Use Triggers Sparingly (Anti-Patterns)
1. **Hidden Side Effects:** Developers debugging an `UPDATE` don't see the hidden Trigger firing behind the scenes.
2. **Performance & Locking:** Triggers run *inside* the caller's transaction—if a Trigger is slow (or worse, calls an external API), it holds locks and blocks everyone!
3. **Modern Alternative:** For auditing history in SQL Server 2016+, prefer **System-Versioned Temporal Tables** (Day 19)—built into the engine with zero custom trigger code!

---

## 4. Daily Practice Exercise
Create `hr.SalaryAuditLog` and `hr.trg_Employees_SalaryAudit`, update 2 employees' salaries in **one** `UPDATE` statement, and verify **both** changes appear in `hr.SalaryAuditLog`!
