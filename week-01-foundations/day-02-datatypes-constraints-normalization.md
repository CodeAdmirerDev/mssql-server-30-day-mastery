# Day 02 — Data Types, Constraints & Normalization (1NF–3NF)

> **Goal:** Learn how to choose the right column **Data Types**, protect your data from bad inputs using **Constraints** (Primary Keys, Foreign Keys, Check, Default), and design clean tables using **Normalization**.

---

## 1. What Are Data Types (and Why Do They Matter)?

When you create a column in SQL Server, you must tell SQL Server **what kind of data** goes inside it. Picking the right type saves memory, prevents bugs (like `"abc"` being stored in an `Age` column), and makes searches much faster.

### The Essential Data Types Explained

| Data Type | What It Stores | Plain-English Example & Best Practice |
| :--- | :--- | :--- |
| **`INT`** | Whole numbers (`-2.1B` to `+2.1B`) | `EmployeeId`, `Quantity`. Uses 4 bytes. Use `BIGINT` only if you expect > 2 billion rows! |
| **`DECIMAL(18, 2)`** | Exact decimal numbers (`18` total digits, `2` after `.`) | **Always use `DECIMAL` for Money/Prices!** Never use `FLOAT` for money because `FLOAT` is approximate and causes rounding bugs (`0.1 + 0.2 = 0.300000004`). |
| **`VARCHAR(n)`** | Variable-length English/ASCII text (1 byte/char) | `ProductCode VARCHAR(20)`. Only uses space for the characters actually stored. |
| **`NVARCHAR(n)`** | Variable-length **Unicode** text (2 bytes/char) | **Use `NVARCHAR` for Names, Addresses, Emails**—supports Hindi, Arabic, Chinese, emojis, and all global languages! |
| **`DATE`** | Calendar date only (`YYYY-MM-DD`) | `BirthDate`, `HireDate`. No time-of-day attached. |
| **`DATETIME2(3)`** | Date + Time (accurate to milliseconds) | `CreatedAt`, `OrderDate`. **Always prefer `DATETIME2` over legacy `DATETIME`** (it is more accurate and uses less space). |
| **`BIT`** | True/False (`1`, `0`, or `NULL`) | `IsActive`, `IsDeleted`. |
| **`UNIQUEIDENTIFIER`** | 128-bit GUID (`3f2504e0-4f89-...`) | Use `NEWSEQUENTIALID()` (not `NEWID()`) if used as a Primary Key, so new rows append neatly instead of fragmenting the table. |

---

## 2. What Are Constraints? (Your Data’s Guardrails)

Without constraints, a buggy app could insert an employee with `-5000` salary, two users with the same email, or an order pointing to a non-existent customer. **Constraints** enforce rules automatically inside the database:

1. **`PRIMARY KEY (PK)`:** Uniquely identifies every single row in a table (no duplicates, no `NULL`s). Usually paired with **`IDENTITY(1,1)`**, which auto-numbers rows `1, 2, 3...`.
2. **`FOREIGN KEY (FK)`:** Links a child row to a valid parent row (e.g., an Employee's `DepartmentId` *must* exist in `hr.Departments`).
3. **`UNIQUE`:** Prevents duplicate values in a non-PK column (e.g., `Email`).
4. **`CHECK`:** Enforces a custom rule (e.g., `Salary > 0`).
5. **`DEFAULT`:** Auto-fills a value if the user doesn't provide one (e.g., `IsActive = 1`).
6. **`NOT NULL`:** Forbids leaving the column empty.

### Annotated Example: Creating Two Linked Tables
```sql
USE LearningDB;
GO

-- Parent Table: Departments
CREATE TABLE hr.Departments
(
    DepartmentId   INT IDENTITY(1, 1) NOT NULL CONSTRAINT PK_Departments PRIMARY KEY,
    DepartmentCode VARCHAR(10)        NOT NULL CONSTRAINT UQ_Departments_Code UNIQUE,
    DepartmentName NVARCHAR(100)      NOT NULL
);
GO

-- Child Table: Employees (linked to Departments!)
CREATE TABLE hr.Employees
(
    EmployeeId   INT IDENTITY(1, 1) NOT NULL CONSTRAINT PK_Employees PRIMARY KEY,
    DepartmentId INT                NOT NULL CONSTRAINT FK_Employees_Dept
                                             FOREIGN KEY REFERENCES hr.Departments(DepartmentId),
    FullName     NVARCHAR(100)      NOT NULL,
    Email        NVARCHAR(150)      NOT NULL CONSTRAINT UQ_Employees_Email UNIQUE,
    Salary       DECIMAL(18, 2)     NOT NULL CONSTRAINT CK_Employees_Salary CHECK (Salary > 0),
    HireDate     DATE               NOT NULL CONSTRAINT DF_Employees_HireDate DEFAULT (CAST(SYSUTCDATETIME() AS DATE)),
    IsActive     BIT                NOT NULL CONSTRAINT DF_Employees_IsActive DEFAULT (1)
);
GO
```

---

## 3. Normalization (1NF → 2NF → 3NF) Made Simple

**Normalization** is just organizing tables so you don't repeat the same data in 10 places (which causes update bugs).

* **1NF (First Normal Form — One value per cell):**
  * ❌ *Bad:* `Skills = 'SQL, Java, Python'` in one cell. (Hard to search or filter!)
  * ✅ *Good:* Create a separate `EmployeeSkills` table with one row per skill.
* **2NF (Second Normal Form — Depend on the whole key):**
  * Applies when a table has a **Composite Primary Key** (e.g., `OrderId + ProductId`). Every other column (like `Quantity`) must depend on *both* `OrderId` and `ProductId`, not just `ProductId` alone (like `ProductName`).
* **3NF (Third Normal Form — No transitive dependencies):**
  * ❌ *Bad:* Storing `DepartmentId`, `DepartmentName`, and `DepartmentHead` on every `Employee` row. If the Department Head changes, you'd have to update 500 employee rows!
  * ✅ *Good:* Store only `DepartmentId` on `Employee`, and keep `DepartmentName` & `DepartmentHead` in `hr.Departments`.

---

## 4. Daily Practice Exercise
1. Run the `hr.Departments` and `hr.Employees` script above in `LearningDB`.
2. Create `sales.Customers` (`CustomerId`, `FullName`, `Email`, `CreatedAt`) and `sales.Orders` (`OrderId`, `CustomerId` FK, `OrderDate`, `TotalAmount` with `CHECK (TotalAmount >= 0)`).
3. Test your `CHECK` constraint by trying to insert an Employee with `Salary = -100`—verify SQL Server blocks it!
