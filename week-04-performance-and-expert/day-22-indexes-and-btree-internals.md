# Day 22 — B-Tree Internals: Clustered, Non-Clustered, Covering & Filtered Indexes

> **Goal:** Understand **why** a table without indexes slows to a crawl, **what** Clustered vs. Non-Clustered Indexes actually look like on disk, and how **Covering (`INCLUDE`)** and **Filtered** indexes make queries 100× faster.

---

## 1. What Is an Index & Why Is It Required?

### What Is It? (Book Index Analogy)
Imagine finding the word `"SARGable"` in a 1,000-page textbook:
* **Without an Index (Table Scan / Heap):** You flip through every single page from Page 1 to Page 1,000.
* **With an Index (B-Tree Seek):** You open the **Index** at the back of the book, see `"SARGable -> Page 412"`, and jump straight to Page 412 in 2 seconds!

---

## 2. Clustered Index vs. Non-Clustered Index

| Feature | **Clustered Index** | **Non-Clustered Index** |
| :--- | :--- | :--- |
| **What it is** | **IS the actual table**, physically sorted by the key (usually Primary Key). | A **separate** sorted lookup structure pointing back to the Clustered Index. |
| **Max per table** | **1** (a book's pages can only be physically sorted one way!). | Up to **999**. |
| **Best Key Choice** | Narrow, unique, ever-increasing (`INT IDENTITY` or `BIGINT`). | Columns frequently used in `WHERE`, `JOIN`, or `ORDER BY`. |

---

## 3. Covering Indexes (`INCLUDE`) — Eliminating Key Lookups

### What Is a Key Lookup & Why Is It Slow?
Suppose `Orders` has a Non-Clustered Index on `(OrderDate)`, and you run:
```sql
SELECT CustomerId, TotalAmount FROM sales.Orders WHERE OrderDate >= '2026-12-01';
```
1. SQL Server uses the Non-Clustered Index to find matching `OrderId`s.
2. **Problem:** `CustomerId` and `TotalAmount` aren't in that index! So SQL Server has to jump back to the Clustered Index **once for every matching row** (**Key Lookup**)!

### ✅ Solution: `INCLUDE` Columns (Covering Index)
Add `INCLUDE (CustomerId, TotalAmount)` to store those extra columns right at the leaf level of the Non-Clustered Index—**zero Key Lookups!**
```sql
CREATE NONCLUSTERED INDEX IX_Orders_OrderDate_Covering
ON sales.Orders (OrderDate)
INCLUDE (CustomerId, TotalAmount);
```

---

## 4. Filtered Indexes (Tiny Indexes for Hot Subsets)

* **What it is:** An index with a `WHERE` clause!
* **Best Example:** An `Outbox` table has 10 million `Processed` rows and only 500 `Unprocessed` (`ProcessedAt IS NULL`) rows:
```sql
-- Only indexes the 500 pending rows instead of all 10 million!
CREATE NONCLUSTERED INDEX IX_Outbox_Pending
ON dbo.IntegrationOutbox (CreatedAt)
WHERE ProcessedAt IS NULL;
```

---

## 5. Daily Practice Exercise
Create a Covering Index on `lab1.Orders (Status)` including `(CustomerId, TotalAmount)` and run `SELECT CustomerId, TotalAmount FROM lab1.Orders WHERE Status = 'Completed';`.
