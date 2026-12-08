# Day 10 — Window Functions Part 2: Running Totals, `LAG()` & `LEAD()`

> **Goal:** Compute **running totals**, **moving averages**, and **row-to-row comparisons** (today vs. yesterday) in one fast pass—without slow `SELF JOIN`s or cursors!

---

## 1. Running Totals (`SUM() OVER (...)`) & The Hidden `RANGE` Performance Trap

### What Is a Running Total?
On Day 1 you sold ₹100; on Day 2 you sold ₹250 (Running Total = ₹350); on Day 3 you sold ₹50 (Running Total = ₹400).

### ⚠️ Crucial Best Practice: `ROWS BETWEEN` vs. Default `RANGE`
If you write `SUM(Amount) OVER (ORDER BY OrderDate)` without specifying a frame, SQL Server silently defaults to **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**, which can spill to `tempdb` on disk and run **10× slower**!
* **Always** add **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** so it runs fast in memory!

### Best Example
```sql
SELECT
    CustomerId,
    OrderDate,
    OrderId,
    TotalAmount,
    SUM(TotalAmount) OVER (
        PARTITION BY CustomerId
        ORDER BY OrderDate, OrderId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningCustomerSpend,
    AVG(TotalAmount) OVER (
        PARTITION BY CustomerId
        ORDER BY OrderDate, OrderId
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS MovingAvgLast3Orders
FROM sales.Orders;
```

**Sample Output (Customer 1):**
| OrderId | OrderDate | TotalAmount | `RunningCustomerSpend` | `MovingAvgLast3Orders` |
| :--- | :--- | :--- | :--- | :--- |
| 10 | 2026-11-01 | 100 | **100** | 100.00 |
| 11 | 2026-11-15 | 200 | **300** | 150.00 |
| 12 | 2026-12-01 | 300 | **600** | 200.00 |
| 13 | 2026-12-05 | 400 | **1,000** | **300.00** *(avg of 200, 300, 400)* |

---

## 2. `LAG()` and `LEAD()` — Comparing Previous & Next Rows

### What Are They & Why Are They Useful?
* **`LAG(Col, 1, Default)`:** Peeks **backward** 1 row (e.g., *"What was the previous order amount?"*).
* **`LEAD(Col, 1, Default)`:** Peeks **forward** 1 row (e.g., *"When is the customer's next order?"*).
* **Why required:** Replaces ugly, slow `SELF JOIN`s when calculating **day-over-day growth** or **time between events**!

```sql
SELECT
    CustomerId,
    OrderId,
    OrderDate,
    TotalAmount,
    LAG(TotalAmount, 1, 0) OVER (
        PARTITION BY CustomerId
        ORDER BY OrderDate, OrderId
    ) AS PrevOrderAmount,
    DATEDIFF(
        DAY,
        LAG(OrderDate) OVER (PARTITION BY CustomerId ORDER BY OrderDate, OrderId),
        OrderDate
    ) AS DaysSinceLastOrder
FROM sales.Orders;
```

---

## 3. `FIRST_VALUE()` & `LAST_VALUE()` (Watch Out for Frame!)
* `FIRST_VALUE(TotalAmount) OVER (PARTITION BY CustomerId ORDER BY OrderDate)` gets the customer's **very first** order amount.
* For `LAST_VALUE()`, remember the default frame stops at `CURRENT ROW`—so you **must** add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to actually reach the last row!

---

## 4. Daily Practice Exercise
Using `lab1.Orders`, write a query showing each order's `OrderId`, `OrderDate`, `TotalAmount`, `RunningTotal`, and `DaysSinceLastOrder` per customer.
