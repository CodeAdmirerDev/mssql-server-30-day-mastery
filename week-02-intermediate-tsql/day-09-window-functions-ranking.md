# Day 09 — Window Functions Part 1: Ranking & Deduplication

> **Goal:** Learn **what** Window Functions are, **how** they differ from `GROUP BY`, and how `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, and `NTILE()` solve Top-N and Duplicate-Deletion problems effortlessly.

---

## 1. What Is a Window Function (vs. `GROUP BY`)?

### What Is It? (Plain English)
* **`GROUP BY`** **collapses** 100 rows into 5 summary rows—you lose the individual employee details.
* A **Window Function (`OVER (...)`)** looks across a "window" of related rows **without collapsing them**—so you keep every individual row *and* add a rank, running total, or group average right next to it!

### Anatomy of `OVER (...)`
```sql
ROW_NUMBER() OVER (
    PARTITION BY DepartmentId   -- Optional: Restart numbering for each Department!
    ORDER BY Salary DESC        -- Required for ranking: Who gets #1, #2, #3?
)
```

---

## 2. `ROW_NUMBER()` vs. `RANK()` vs. `DENSE_RANK()`

### Why Do We Have 3 Different Ranking Functions?
Because **ties** (two people with the exact same salary!) need different handling depending on the business question.

### Visual Example
Suppose Engineering has 4 employees with salaries `[120k, 100k, 100k, 80k]`:

```sql
SELECT
    FullName,
    Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum,
    RANK()       OVER (ORDER BY Salary DESC) AS RankNum,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRankNum
FROM hr.Employees;
```

| FullName | Salary | `ROW_NUMBER` | `RANK` | `DENSE_RANK` |
| :--- | :--- | :--- | :--- | :--- |
| Alice | 120,000 | **1** | **1** | **1** |
| Bob | 100,000 | **2** | **2** | **2** |
| Charlie | 100,000 | **3** *(Arbitrary tie break!)* | **2** *(Tie!)* | **2** *(Tie!)* |
| Diana | 80,000 | **4** | **4** *(Skips 3!)* | **3** *(No gap!)* |

* **Use `ROW_NUMBER()`** when you need a **strictly unique** number per row (e.g., **deleting duplicates**, **pagination**).
* **Use `RANK()`** for sports/leaderboards (two people tied for 2nd means the next person is 4th).
* **Use `DENSE_RANK()`** for **"Find the 2nd / 3rd highest salary"** (with `DENSE_RANK()`, Diana is #3, whereas `RANK()` skipped #3!).

---

## 3. Real-World Superpower: Deduplicating a Table

### Problem
Due to an import bug, `sales.Customers` has duplicate rows with the same `Email`. Keep **only the newest row** and delete the rest!

```sql
;WITH RankedEmails AS (
    SELECT
        CustomerId,
        Email,
        UpdatedAt,
        ROW_NUMBER() OVER (
            PARTITION BY Email
            ORDER BY UpdatedAt DESC, CustomerId DESC
        ) AS rn
    FROM sales.Customers
)
-- Step 1: Always preview with SELECT * FROM RankedEmails WHERE rn > 1;
-- Step 2: Delete duplicates directly through the CTE!
DELETE FROM RankedEmails
WHERE rn > 1;
```
*(Yes! In SQL Server, deleting from a CTE backed by a single table deletes the underlying table rows cleanly!)*

---

## 4. `NTILE(N)` — Bucketing Rows Into Quartiles / Percentiles
* **What it is:** Splits ordered rows into `N` roughly equal buckets (e.g., `NTILE(4)` divides customers into Top 25% VIPs, 2nd 25%, etc.).
```sql
SELECT FullName, Salary, NTILE(4) OVER (ORDER BY Salary DESC) AS SalaryQuartile
FROM hr.Employees;
```

---

## 5. Daily Practice Exercise
1. Write a query using `DENSE_RANK() OVER (PARTITION BY DepartmentId ORDER BY Salary DESC)` to find the **2nd highest-paid employee in every department**.
2. Insert a duplicate row into a test table and delete the older duplicate using `ROW_NUMBER()` + `CTE`.
