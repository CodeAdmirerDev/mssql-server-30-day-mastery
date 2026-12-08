# Day 28 — Backup/Restore, High Availability & Azure SQL Basics

> **Goal:** Understand how production databases survive hardware crashes, accidental `DROP TABLE`s, and cloud scaling.

---

## 1. Recovery Models & Backup Types

### Recovery Models
* **SIMPLE:** Automatically truncates the `.ldf` log—easy to manage, **no point-in-time restore** (only restore to last backup). Good for Dev/Test.
* **FULL:** Keeps every transaction in `.ldf` until you run a **Transaction Log Backup**—enables **Point-in-Time Recovery** (e.g., *"Restore to 2:14:59 PM right before someone ran `DELETE` without a `WHERE`!"*). Mandatory for Production!

### The 3 Backup Types
1. **`FULL` Backup:** Complete copy of the entire database (e.g., weekly Sunday 2 AM).
2. **`DIFFERENTIAL` Backup:** Only changes since the *last FULL backup* (e.g., nightly).
3. **`TRANSACTION LOG` Backup:** Only log records since the *last Log backup* (e.g., every 15 minutes—also prevents `.ldf` from filling the disk!).

---

## 2. High Availability (HA) & Disaster Recovery (DR)
* **Always On Availability Groups (AG):** Keeps synchronous/asynchronous live replicas across multiple servers—automatic failover in seconds + **Read-Only Routing** (send heavy reporting queries to a secondary replica!).
* **RPO vs. RTO:**
  * **RPO (Recovery Point Objective):** Max acceptable data loss (e.g., 0 minutes vs. 15 minutes).
  * **RTO (Recovery Time Objective):** Max acceptable downtime (e.g., 30 seconds failover).

---

## 3. SQL Server On-Prem vs. Azure SQL Options

| Option | What It Is | Best For |
| :--- | :--- | :--- |
| **SQL Server on Azure VM (IaaS)** | Full Windows/Linux VM you manage | Legacy apps needing OS-level access / SSRS / full control |
| **Azure SQL Managed Instance (PaaS)** | Near-100% SQL Server compatibility (Agent, Cross-DB, CLR) with managed backups/patching | Lift-and-shift enterprise migrations |
| **Azure SQL Database (PaaS)** | Single serverless/hyperscale database, zero OS/patching, auto-scaling | Modern cloud-native microservices & SaaS apps |

---

## 4. Daily Practice Exercise
Run `SELECT name, recovery_model_desc FROM sys.databases;` and practice taking a `BACKUP DATABASE LearningDB TO DISK = 'C:\Temp\LearningDB.bak' WITH COMPRESSION, INIT;` (ensure folder exists).
