# Day 02 — Data Types, Constraints & Normalization (1NF–3NF)

> **Goal:** Pick the right SQL Server data types (saving storage & boosting index speed) and enforce data integrity at the database level using **Constraints**.

---

## 1. Choosing the Right Data Types (Best Practices)

| Category | Use This | Avoid / Watch Out |
| :--- | :--- | :--- |
| **Integers** | `INT` (up to 2.1B), `BIGINT` (8 bytes), `SMALLINT` / `TINYINT` | Don't use `BIGINT` for a 10-row lookup table; don't use `INT` if rows > 2B. |
| **Decimals / Money** | `DECIMAL(18, 2)` or `DECIMAL(19, 4)` | **Avoid `FLOAT`/`REAL`** for money (rounding errors!); prefer `DECIMAL` over `MONEY`. |
| **Strings** | `VARCHAR(n)` (ASCII, 1 byte/char) or `NVARCHAR(n)` (Unicode, 2 bytes/char) | Never use `CHAR(200)` for variable-length names; never use deprecated `TEXT`/`NTEXT` (use `VARCHAR(MAX)`/`NVARCHAR(MAX)`). |
| **Dates & Times** | **`DATETIME2(3)`** or **`DATETIMEOFFSET`** (UTC + timezone) or **`DATE`** | **Avoid legacy `DATETIME`** (less accurate, rounds to `.000`, `.003`, `.007` ms!). |
| **Booleans** | `BIT` (`0`, `1`, `NULL`) | — |
| **GUIDs** | `UNIQUEIDENTIFIER` (`NEWSEQUENTIALID()` for PKs!) | Avoid `NEWID()` as a Clustered PK—random GUIDs cause massive **page splits / index fragmentation**! |

---

## 2. Constraints (Your Data's Bodyguards)

```sql
CREATE TABLE hr.Departments
(
    DepartmentId   INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Departments PRIMARY KEY,
    DepartmentCode VARCHAR(10)       NOT NULL CONSTRAINT UQ_Departments_Code UNIQUE,
    DepartmentName NVARCHAR(100)     NOT NULL
);

CREATE TABLE hr.Employees
(
    EmployeeId   INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Employees PRIMARY KEY,
    DepartmentId INT               NOT NULL CONSTRAINT FK_Employees_Dept FOREIGN KEY REFERENCES hr.Departments(DepartmentId),
    FullName     NVARCHAR(100)     NOT NULL,
    Email        NVARCHAR(150)     NOT NULL CONSTRAINT UQ_Employees_Email UNIQUE,
    Salary       DECIMAL(18, 2)    NOT NULL CONSTRAINT CK_Employees_Salary CHECK (Salary > 0),
    HireDate     DATE              NOT NULL CONSTRAINT DF_Employees_HireDate DEFAULT (CAST(SYSUTCDATETIME() AS DATE)),
    IsActive     BIT               NOT NULL CONSTRAINT DF_Employees_IsActive DEFAULT (1)
);
```

---

## 3. Normalization (1NF → 2NF → 3NF) in Plain English
* **1NF (Atomic Values & No Repeating Groups):** Every cell holds **one** value (never store `"Java,SQL,Python"` in one `Skills` column—use a child table!).
* **2NF (No Partial Dependencies):** Every non-key column depends on the **entire** Primary Key (matters for composite PKs).
* **3NF (No Transitive Dependencies):** Non-key columns shouldn't depend on other non-key columns (e.g., store `DepartmentId` on `Employee`, not `DepartmentName` + `DepartmentLocation`!).

---

## 4. Daily Practice Exercise
Create `sales.Customers` and `sales.Orders` inside `LearningDB` with explicit `PK_`, `FK_`, `UQ_`, `CK_` (`TotalAmount >= 0`), and `DF_` (`OrderDate = SYSUTCDATETIME()`) constraints.
