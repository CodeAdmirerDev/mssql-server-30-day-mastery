# Day 02 — Data Types, Constraints & Normalization (1NF–3NF)

> **Goal:** Understand **why** every column needs the right Data Type, **how** Constraints protect your database from corrupt data, and **what 1NF, 2NF, and 3NF actually mean** with clear Before/After examples.

---

## 1. Data Types: What They Are & Why They Matter

### What Is a Data Type?
A **Data Type** tells SQL Server what kind of value a column is allowed to hold (numbers, text, dates, true/false) and how much memory/disk to reserve for it.

### Why Is Choosing the Right Data Type Required?
1. **Prevents Invalid Data:** You can't accidentally store `"hello"` in a `Salary` column.
2. **Saves Storage & RAM:** A smaller data type means more rows fit in SQL Server's Buffer Pool (RAM), making queries faster!
3. **Accurate Math & Sorting:** If you store numbers as text (`'10'`, `'2'`), sorting puts `'10'` *before* `'2'` alphabetically!

### Essential Data Types Explained

| Data Type | What It Stores | Why Use It (vs. Alternatives) | Best Example |
| :--- | :--- | :--- | :--- |
| **`INT`** | Whole numbers (`-2.1B` to `+2.1B`, 4 bytes) | Compact and fast for IDs & quantities. Use `BIGINT` (8 bytes) *only* if rows will exceed 2 billion. | `EmployeeId INT` |
| **`DECIMAL(18, 2)`** | Exact decimal (`18` digits total, `2` after `.`) | **Required for Money!** `FLOAT` uses binary approximations and causes penny-rounding errors (`0.1 + 0.2 != 0.3`). | `Salary DECIMAL(18, 2)` |
| **`VARCHAR(n)`** | Variable-length English/ASCII text (1 byte/char) | Only uses disk space for the actual characters stored (unlike `CHAR(n)` which pads with spaces!). | `CountryCode VARCHAR(5)` |
| **`NVARCHAR(n)`** | Variable-length **Unicode** text (2 bytes/char) | **Required for global Names, Addresses, Emails**—supports Hindi, Arabic, Chinese, accents, and emojis. | `FullName NVARCHAR(100)` |
| **`DATE`** | Calendar date only (`2026-12-08`) | No time component—great for Birthdays or Hire Dates so time zones don't confuse you. | `HireDate DATE` |
| **`DATETIME2(3)`** | Date + Time (to milliseconds) | **Prefer over legacy `DATETIME`** (more accurate, wider year range `0001–9999`, smaller storage). | `OrderDate DATETIME2(3)` |
| **`BIT`** | `1` (True), `0` (False), or `NULL` | Uses just 1 bit per row instead of storing `"Yes"`/`"No"` strings. | `IsActive BIT` |
| **`UNIQUEIDENTIFIER`** | 128-bit GUID (`3f2504e0-...`) | Globally unique across servers. Use `NEWSEQUENTIALID()` (not `NEWID()`) for PKs to avoid index fragmentation. | `RowGuid UNIQUEIDENTIFIER` |

---

## 2. Constraints: What They Are & Why They Are Required

### What Is a Constraint?
A **Constraint** is an automatic rule attached to a table column. If any user or app tries to insert/update data that breaks the rule, SQL Server **rejects it immediately**.

| Constraint | What It Does | Why It Is Required (What Breaks Without It) |
| :--- | :--- | :--- |
| **`PRIMARY KEY (PK)`** | Uniquely identifies each row (no duplicates, no `NULL`s). Often paired with `IDENTITY(1,1)` to auto-number `1, 2, 3...`. | Without a PK, you could have two identical rows and no reliable way to update or delete just one of them! |
| **`FOREIGN KEY (FK)`** | Ensures a value in Child table exists in Parent table. | Without an FK, you could create an Order for `CustomerId = 9999` when Customer `9999` doesn't even exist ("orphan records")! |
| **`UNIQUE`** | Forbids duplicate values in a column (e.g., `Email`). | Prevents two users from registering with the exact same email address. |
| **`CHECK`** | Validates a custom condition (e.g., `Salary > 0`). | Prevents buggy apps from saving negative prices or `-5` quantity. |
| **`DEFAULT`** | Supplies an automatic value if none is provided. | Automatically sets `IsActive = 1` or `CreatedAt = SYSUTCDATETIME()` on insert. |
| **`NOT NULL`** | Forbids empty (`NULL`) values. | Ensures required fields like `FullName` are never left blank. |

### Complete Example: Creating Two Linked Tables
```sql
USE LearningDB;
GO

CREATE TABLE hr.Departments
(
    DepartmentId   INT IDENTITY(1, 1) NOT NULL CONSTRAINT PK_Departments PRIMARY KEY,
    DepartmentCode VARCHAR(10)        NOT NULL CONSTRAINT UQ_Departments_Code UNIQUE,
    DepartmentName NVARCHAR(100)      NOT NULL
);
GO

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

## 3. Normalization (1NF, 2NF, 3NF) Explained in Plain English

### What Is Normalization & Why Is It Required?
**Normalization** is the step-by-step process of organizing tables to eliminate **duplicate data** and **3 dangerous bugs (Anomalies)**:
1. **Update Anomaly:** Updating a Department Head's name requires editing 500 Employee rows—miss 1 row and your data contradicts itself!
2. **Insert Anomaly:** You can't add a new Department until at least 1 Employee joins it (if Department info only lives inside the Employee table).
3. **Delete Anomaly:** If the last Employee in Marketing leaves and you delete their row, you accidentally delete the Marketing Department's existence too!

---

### 1NF (First Normal Form) — "One Value Per Cell, No Repeating Columns"

* **What It Is:** Every column must hold **atomic (single, indivisible)** values—no comma-separated lists, and no `Skill1, Skill2, Skill3` repeating columns.
* **Why It Is Required:** Suppose you store `'SQL, Python, Azure'` in one `Skills` cell. How do you find all employees who know `SQL`? You'd have to use slow `LIKE '%SQL%'` scans, and you can't enforce a Foreign Key or count skills cleanly!

**❌ Violates 1NF:**
| EmployeeId | FullName | Skills |
| :--- | :--- | :--- |
| 1 | Alice | `SQL, Python` |
| 2 | Bob | `Java, SQL` |

**✅ Fixed (1NF) — Split into a Child Table:**
| EmployeeId | FullName |
| :--- | :--- |
| 1 | Alice |
| 2 | Bob |

**`hr.EmployeeSkills`**
| EmployeeId | SkillName |
| :--- | :--- |
| 1 | `SQL` |
| 1 | `Python` |
| 2 | `Java` |
| 2 | `SQL` |

---

### 2NF (Second Normal Form) — "Depend on the ENTIRE Primary Key"

* **What It Is:** First, the table must be in **1NF**. Second, if the table has a **Composite Primary Key** (2+ columns combined as the PK, like `(OrderId, ProductId)`), every non-key column must depend on **both** columns—not just half of the key!
* **Why It Is Required:** Look at `OrderItems` below where the PK is `(OrderId, ProductId)`:

**❌ Violates 2NF:**
| OrderId (PK) | ProductId (PK) | Quantity | ProductName *(depends ONLY on ProductId!)* |
| :--- | :--- | :--- | :--- |
| 1001 | 55 | 2 | Laptop |
| 1002 | 55 | 1 | Laptop |

*Problem:* `"Laptop"` is repeated on every single order! If you rename `"Laptop"` to `"Pro Laptop"`, you have to update 10,000 order rows!

**✅ Fixed (2NF):** Move `ProductName` into a separate `Products` table keyed by `ProductId`, and keep only `Quantity` (which depends on *both* `OrderId` and `ProductId`) in `OrderItems`.

---

### 3NF (Third Normal Form) — "No Column Should Depend on Another Non-Key Column"

* **What It Is:** First, the table must be in **2NF**. Second, no non-key column can depend on another non-key column ("Transitive Dependency").
* **Why It Is Required:** Look at `Employees` below where `EmployeeId` is the Primary Key:

**❌ Violates 3NF:**
| EmployeeId (PK) | FullName | DepartmentId | DepartmentName *(depends on DepartmentId, NOT EmployeeId!)* |
| :--- | :--- | :--- | :--- |
| 1 | Alice | 10 | Engineering |
| 2 | Bob | 10 | Engineering |

*Problem:* `DepartmentName` describes `DepartmentId`, not `EmployeeId`. If Engineering is renamed to `"Product Engineering"`, you'd have to update Alice, Bob, and 200 other rows!

**✅ Fixed (3NF):** Keep only `DepartmentId` (FK) in `Employees`, and store `DepartmentName` once in `hr.Departments`.

---

## 4. Daily Practice Exercise
1. Run the `hr.Departments` and `hr.Employees` script in `LearningDB`.
2. Create `sales.Customers` and `sales.Orders` (with `PK_`, `FK_`, `CK_`, `DF_` constraints).
3. Try inserting an Employee with `Salary = -500`—observe the `CHECK` constraint blocking the bad data!
