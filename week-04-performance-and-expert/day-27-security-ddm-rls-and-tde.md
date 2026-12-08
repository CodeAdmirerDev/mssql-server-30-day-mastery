# Day 27 — Security: Logins vs. Users, DDM, RLS & Encryption

> **Goal:** Protect sensitive PII and multi-tenant data inside the SQL Server engine itself—even if an application bug tries to leak it.

---

## 1. Logins vs. Users & Principle of Least Privilege
* **Login (Server-level, in `master`):** Authenticates *who you are* to the SQL Server instance (`CREATE LOGIN`).
* **User (Database-level, in `LearningDB`):** Maps a Login into a specific database and grants permissions (`CREATE USER`).
* **Best Practice:** Never run your app as `sa` or `db_owner`! Grant the app account only `db_datareader`, `db_datawriter`, or `EXECUTE` on specific schemas/procs.

---

## 2. Dynamic Data Masking (DDM)
* **What it is:** Automatically hides sensitive columns (`Email`, `Phone`, `Salary`) from non-privileged users in query results—without changing application code!
```sql
CREATE TABLE hr.SensitiveProfiles (
    ProfileId INT PRIMARY KEY,
    Email     NVARCHAR(100) MASKED WITH (FUNCTION = 'email()') NOT NULL,
    Phone     VARCHAR(20)   MASKED WITH (FUNCTION = 'partial(2, "XXXXXX", 2)') NOT NULL,
    Salary    DECIMAL(18,2) MASKED WITH (FUNCTION = 'default()') NOT NULL
);
-- Non-privileged users see: "aXXX@XXXX.com", "98XXXXXX12", "0.00"
-- Grant real values only to Payroll: GRANT UNMASK TO [PayrollRole];
```

---

## 3. Row-Level Security (RLS)
* **What it is:** Automatically filters rows per tenant or user inside the SQL Engine—so Tenant A can **never** accidentally read Tenant B's rows, even if a developer forgets `WHERE TenantId = ...`!
```sql
CREATE SCHEMA Security;
GO
CREATE FUNCTION Security.fn_TenantFilter(@TenantId INT)
RETURNS TABLE WITH SCHEMABINDING
AS
RETURN SELECT 1 AS fn_result
WHERE @TenantId = CAST(SESSION_CONTEXT(N'TenantId') AS INT);
GO

CREATE SECURITY POLICY Security.TenantPolicy
ADD FILTER PREDICATE Security.fn_TenantFilter(TenantId) ON sales.Orders
WITH (STATE = ON);
GO
-- App sets tenant once per connection: EXEC sp_set_session_context @key = N'TenantId', @value = 42;
```

---

## 4. TDE (Transparent Data Encryption)
Encrypts the physical `.mdf`, `.ldf`, and `.bak` backup files at rest using AES-256—so if someone steals a hard drive or backup file, they cannot read it without the certificate!

---

## 5. Daily Practice Exercise
Create `hr.SensitiveProfiles` with `MASKED WITH`, create a test user with `SELECT` only (no `UNMASK`), run `EXECUTE AS USER = 'TestUser'; SELECT * FROM hr.SensitiveProfiles; REVERT;` and observe the masked output!
