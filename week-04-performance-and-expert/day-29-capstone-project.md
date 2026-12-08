# Day 29 — Capstone Project: High-Scale Multi-Tenant Order & Audit Backend

> **Goal:** Combine **all 4 weeks** of skills into one production-grade SQL Server backend featuring Normalized 3NF + Temporal Tables, Covering & Filtered Indexes, TVPs, JSON Ingestion, `XACT_ABORT` + `TRY...CATCH`, Keyset Pagination, and Row-Level Security!

---

## Architecture Checklist
Build inside a dedicated `capstone` schema in `LearningDB`:

1. **Multi-Tenant Schema (`3NF` + Constraints):**
   * `capstone.Tenants (TenantId, TenantName)`
   * `capstone.Products (ProductId, TenantId, Sku, UnitPrice, Stock)` — **System-Versioned Temporal Table** for full price/stock audit history!
   * `capstone.Orders (OrderId, TenantId, CustomerEmail, OrderDate, Status, TotalAmount)` — `CustomerEmail` masked via **Dynamic Data Masking (`email()`)**.
   * `capstone.OrderLines (OrderLineId, OrderId, ProductId, Quantity, UnitPrice)`.
2. **Performance & Indexing:**
   * Create a **Covering Index** on `capstone.Orders (TenantId, OrderDate DESC, OrderId DESC) INCLUDE (Status, TotalAmount)` for instant Keyset Pagination.
   * Create a **Filtered Index** on `capstone.Orders (OrderDate) WHERE Status = 'Pending'` for the background fulfillment worker!
   * Enable **`READ_COMMITTED_SNAPSHOT ON`** (`RCSI`) to eliminate reader/writer blocking.
3. **Batch Ingestion Stored Procedure:**
   * `capstone.usp_CreateOrderFromJson (@TenantId INT, @CustomerEmail NVARCHAR(150), @ItemsJson NVARCHAR(MAX))`
   * Uses `SET NOCOUNT ON; SET XACT_ABORT ON;`, `TRY...CATCH` + `THROW;`, validates `ISJSON(@ItemsJson)`, shreds with `OPENJSON()`, deducts stock atomically (`WHERE Stock >= Qty`), and commits!
4. **Keyset Pagination & Analytics:**
   * `capstone.usp_GetOrdersPage` using Keyset Seek (`OrderDate, OrderId`) + `SUM(TotalAmount) OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`.
5. **Security:**
   * Apply a **Row-Level Security (`RLS`)** policy on `capstone.Orders` using `SESSION_CONTEXT(N'TenantId')`.

---

## Verification Checklist
* [ ] Test `usp_CreateOrderFromJson` with insufficient stock → verify the entire order rolls back (`XACT_STATE()`).
* [ ] Query `capstone.Products FOR SYSTEM_TIME ALL` → verify stock deductions are audited automatically.
* [ ] Press `Ctrl + M` in SSMS on `usp_GetOrdersPage` → verify **Index Seek** (no Table Scan, no Key Lookup!).
