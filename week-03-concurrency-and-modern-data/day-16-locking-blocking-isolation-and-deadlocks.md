# Day 16 — Locking, Blocking, Isolation Levels & Deadlocks

> **Goal:** Understand **why** two queries sometimes freeze waiting on each other (**Blocking**), **why** `WITH (NOLOCK)` is a dangerous trap, **how** `RCSI` solves it, and **how** to prevent **Deadlocks**.

---

## 1. Locking vs. Blocking vs. Deadlocks (Plain English)

* **Locking (Normal & Good):** When User A updates Row 5, SQL Server puts an **Exclusive (`X`) Lock** on Row 5 so User B doesn't overwrite it mid-transaction.
* **Blocking (Waiting):** User B tries to read Row 5 and waits politely until User A finishes `COMMIT`. (Only bad if User A holds a transaction open for 30 seconds!)
* **Deadlock (Circular Wait):**
  * User A locks **Account 1** and wants **Account 2**.
  * User B locks **Account 2** and wants **Account 1**.
  * Both wait forever! SQL Server detects this within ~5 seconds, picks a **"Deadlock Victim"**, kills it with **Error `1205`**, and rolls it back so the other user can finish.

---

## 2. Isolation Levels & Why `WITH (NOLOCK)` Is Dangerous

### What Is an Isolation Level?
It controls the trade-off between **data accuracy** and **blocking**.

### ❌ Why `WITH (NOLOCK)` (`READ UNCOMMITTED`) Is a Trap
Beginners slap `WITH (NOLOCK)` on queries to stop blocking. Here is what actually happens:
1. **Dirty Reads:** You read ₹5,000 that User A is *about to `ROLLBACK`*—your report shows fake money that never existed!
2. **Missing or Duplicate Rows:** If a B-tree page splits while you scan without locks, you can literally **skip rows** or **count the same row twice**!

### ✅ The Real Solution: `RCSI` (Read Committed Snapshot Isolation)
When you turn on **RCSI** once at the database level:
```sql
ALTER DATABASE LearningDB SET READ_COMMITTED_SNAPSHOT ON;
```
* **How it works:** When User A updates Row 5, SQL Server keeps the **last committed version** of Row 5 in `tempdb`. When User B runs a `SELECT`, they read the clean committed version **immediately with ZERO blocking and ZERO dirty reads!**

| Isolation Level | Dirty Reads? | Readers Block Writers? | Notes |
| :--- | :--- | :--- | :--- |
| **`READ UNCOMMITTED` (`NOLOCK`)** | ❌ Yes | No | Dangerous for financial/accurate reports! |
| **`READ COMMITTED` (Default)** | ✅ No | **Yes** (Shared locks) | Safe, but heavy reports can block writes. |
| **`READ COMMITTED` + `RCSI`** | ✅ No | **No!** (Row versioning) | **Best Practice default for modern apps!** |
| **`SERIALIZABLE`** | ✅ No | Yes (Range locks) | Strictest—prevents phantom inserts, highest blocking. |

---

## 3. How to Prevent Deadlocks
1. **Access tables in the same order:** If every procedure locks `Orders` first and `OrderLines` second, circular waits cannot happen!
2. **Keep transactions tiny:** Never call external HTTP APIs or wait for user input *inside* `BEGIN TRANSACTION`.
3. **Add proper Indexes:** Fewer scanned rows = fewer locked rows!

---

## 4. Daily Practice Exercise
Open **two** SSMS query tabs on `LearningDB`:
1. Tab 1: Run `BEGIN TRAN; UPDATE lab1.Customers SET Country = 'UK' WHERE CustomerId = 1;` (do NOT commit yet).
2. Tab 2: Run `SELECT * FROM lab1.Customers WHERE CustomerId = 1;` — watch it wait (Blocked!).
3. Tab 1: Run `ROLLBACK;` — watch Tab 2 finish instantly! Now enable `RCSI` and repeat to see Tab 2 return immediately without waiting!
