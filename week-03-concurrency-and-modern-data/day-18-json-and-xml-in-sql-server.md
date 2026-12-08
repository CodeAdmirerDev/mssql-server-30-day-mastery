# Day 18 — JSON & XML in SQL Server

> **Goal:** Modern APIs speak **JSON**. Learn how to accept a JSON array from a REST API and insert it into SQL tables in 1 query (`OPENJSON`), and how to return nested JSON directly from SQL (`FOR JSON PATH`).

---

## 1. Why Handle JSON Inside SQL Server?
Instead of deserializing a 500-item JSON payload in C#/Node and running 500 separate `INSERT`s, you can pass the **single JSON string** straight to SQL Server and let **`OPENJSON()`** shred it into rows in milliseconds!

---

## 2. Reading & Shredding JSON (`OPENJSON`, `JSON_VALUE`, `JSON_QUERY`)

* **`JSON_VALUE(json, '$.path')`:** Extracts a **single scalar value** (`string`, `number`, `boolean`).
* **`JSON_QUERY(json, '$.path')`:** Extracts a **nested JSON object or array**.
* **`OPENJSON(json) WITH (...)`:** Turns a JSON array into a **relational table** with typed columns!

### Best Example: Bulk-Inserting a JSON Order Payload
```sql
DECLARE @Payload NVARCHAR(MAX) = N'{
  "customerEmail": "aarav@example.com",
  "items": [
    { "productId": 101, "qty": 2, "price": 500.00 },
    { "productId": 102, "qty": 1, "price": 1200.00 }
  ]
}';

-- Validate JSON first!
IF ISJSON(@Payload) = 0
    THROW 50010, 'Invalid JSON payload.', 1;

-- Extract scalar header field
SELECT JSON_VALUE(@Payload, '$.customerEmail') AS CustomerEmail;

-- Shred the "items" array into rows & columns!
SELECT
    j.ProductId,
    j.Qty,
    j.Price,
    j.Qty * j.Price AS LineTotal
FROM OPENJSON(@Payload, '$.items')
WITH (
    ProductId INT            '$.productId',
    Qty       INT            '$.qty',
    Price     DECIMAL(18, 2) '$.price'
) AS j;
```

---

## 3. Returning Nested JSON (`FOR JSON PATH`)

```sql
SELECT
    c.CustomerId   AS [id],
    c.FullName     AS [name],
    (
        SELECT o.OrderId AS [orderId], o.TotalAmount AS [amount]
        FROM lab1.Orders AS o
        WHERE o.CustomerId = c.CustomerId
        FOR JSON PATH
    ) AS [orders]
FROM lab1.Customers AS c
FOR JSON PATH, ROOT('customers');
```
*(Bonus: Store semi-structured JSON in an `NVARCHAR(MAX)` column with `CONSTRAINT CK_ValidJson CHECK (ISJSON(MetadataJson) = 1)`—and in SQL Server 2025 / Azure SQL, use the native **`JSON`** data type!)*

---

## 4. Daily Practice Exercise
1. Take a JSON array of 3 products and use `OPENJSON() WITH (...)` to `INSERT` them into a `#Products` temp table in a single statement.
2. Query `lab1.Customers` + `lab1.Orders` with `FOR JSON PATH, ROOT('data')` and inspect the formatted JSON output.
