# PostgreSQL Internal Architecture Notes

## 1. Dirty Buffers & Dirty Pages

In PostgreSQL, a **dirty buffer** (or **dirty page**) is an 8 KB block of data that has been modified in memory (`shared_buffers`) by a query, but has not yet been written back to the physical data files on disk.

When a page is loaded from disk into memory and remains unchanged, it is called a **clean buffer**. Once an `INSERT`, `UPDATE`, `DELETE`, or even a `SELECT` (updating hint bits) modifies that data in RAM, PostgreSQL flags it as "dirty".

### Why PostgreSQL Uses Dirty Buffers
Writing directly to disk every time a row changes would make the database extremely slow. Instead, PostgreSQL uses a deferred-write strategy:

* **Fast Transactions.** Changes are made rapidly in RAM.
* **Batching I/O.** If a page is updated multiple times in a few seconds, PostgreSQL modifies it in memory repeatedly and only writes the final version to disk once later on.
* **Crash Safety via WAL.** Even though dirty pages sit in memory unsaved to the main data files, your data is still safe. PostgreSQL writes every change sequentially to the **Write-Ahead Log (WAL)** on disk *before* marking the page dirty in memory. If the server crashes, PostgreSQL replays the WAL to recover those dirty changes.

### How Dirty Buffers Get Written to Disk
Before a dirty buffer can be evicted from memory to make room for new data, it must be flushed to disk. PostgreSQL handles this through three mechanisms:

1. **Checkpointer.** A periodic background process that flushes all dirty buffers to disk at once to establish a consistent recovery point.
2. **Background Writer (`bgwriter`).** A continuous process that slowly trickles dirty buffers out to disk in the background so that memory always has clean slots ready.
3. **Backend Processes (Query Workers).** If a user query needs a free memory slot and none are clean, the query process itself is forced to stop, write a dirty buffer to disk, and wait for the I/O to finish before continuing. *(Note: Seeing high `written` counts in `EXPLAIN (ANALYZE, BUFFERS)` indicates this is happening.)*

### How to Inspect Them
You can view how many dirty buffers are currently sitting in your memory using the `pg_buffercache` extension:

```sql
CREATE EXTENSION IF NOT EXISTS pg_buffercache;

SELECT isdirty, count(*) 
FROM pg_buffercache 
GROUP BY isdirty;
```

---

## 2. Core Memory Areas & Background Workers

To understand how PostgreSQL components fit together, picture the database as an assembly line divided into **shared memory** (RAM) and **background worker processes** (programs running continuously behind the scenes).

### The Durability Pipeline: `wal_buffers` & `wal_writer`
Because dirty pages stay in RAM for a while, PostgreSQL needs a way to guarantee your data isn't lost if the power goes out. It does this using the **Write-Ahead Log (WAL)**—an append-only history of every change made to the database.

* **`wal_buffers` (Memory):** A small staging area in RAM. When a query changes a row, PostgreSQL first writes a record of that change into `wal_buffers` (and then modifies the data page in `shared_buffers`, marking it dirty). Writing to RAM is practically instant.
* **`wal_writer` (Background Process):** A worker process that wakes up frequently (every 200 milliseconds by default) to flush records from `wal_buffers` down to permanent **WAL segment files** on disk.
  * *Note:* When a transaction runs `COMMIT`, PostgreSQL doesn't wait for `wal_writer`—the query process immediately forces `wal_buffers` to flush to disk so the commit is 100% crash-safe. `wal_writer` handles the continuous background flow for uncommitted or asynchronous transactions.

### The Recovery & I/O Managers: `checkpointer` & `archiver`
Once WAL files are on disk, PostgreSQL uses them to manage disk writes and backups.

* **`checkpointer` (Background Process):** Periodically (e.g., every 5 minutes), it wakes up, takes *all* dirty buffers currently sitting in `shared_buffers`, writes them to the permanent table files on disk, and drops a marker in the WAL saying: *"Everything before this point is safely saved on disk."* If a crash happens, recovery only needs to replay WAL records generated *after* the last checkpoint.
* **`archiver` (Background Process):** WAL files on disk are eventually recycled and overwritten after a checkpoint passes. If Point-in-Time Recovery (PITR) is enabled, the **archiver** copies completed WAL files to a safe backup location (such as object storage, a network drive, or a backup server) before they get recycled.

### Maintenance & Operations: `autovacuum` & `logger`
While data flows through memory and disk, two other workers keep the database healthy and observable.

* **`autovacuum` (Background Launcher + Workers):** PostgreSQL uses **MVCC (Multi-Version Concurrency Control)**. When you `UPDATE` or `DELETE` a row, PostgreSQL doesn't immediately erase the old data; it marks the old version as "dead" so other active queries can still read the snapshot they started with, and writes the new version elsewhere.
  * Over time, dead rows waste space and slow down queries (called **bloat**).
  * The **autovacuum launcher** monitors tables and spawns **autovacuum worker** processes to clean up dead rows, reclaim space for reuse, and update table statistics (`ANALYZE`) so the query planner makes smart decisions.
* **`logger` / Logging Collector (Background Process):** Every background process and user session generates diagnostic messages—errors, slow query warnings, checkpoint timings, and connection logs. The **logger** captures this stream of messages from standard error (`stderr`) and safely writes and rotates them into log files on disk without slowing down database queries.

### Summary Table

| Component | Type | Primary Job |
| :--- | :--- | :--- |
| **`wal_buffers`** | Memory (RAM) | Temporarily holds change logs before they hit disk. |
| **`wal_writer`** | Process | Flushes `wal_buffers` to WAL files on disk. |
| **`checkpointer`** | Process | Flushes all dirty data pages to table files to create a crash-recovery baseline. |
| **`archiver`** | Process | Copies completed WAL files to external storage for backups. |
| **`autovacuum`** | Process | Removes dead rows left by updates/deletes and updates query planner stats. |
| **`logger`** | Process | Collects error and activity messages and writes them to log files. |

---

## 3. Step-by-Step Lifecycle of an `UPDATE` Query

Here is how a single `UPDATE` query travels through PostgreSQL's memory, MVCC engine, and background workers:

### Step 1: Connection & Query Planning
1. **Backend Process:** When an application connects, the main `postmaster` process spawns a dedicated **Backend Process** to handle the session.
2. **Parse, Rewrite, Plan:** The backend checks syntax, consults table statistics (kept fresh by `autovacuum`), and decides the fastest way to find the target row (e.g., using an index).

### Step 2: Reading the Page into Memory (`shared_buffers`)
1. **Buffer Lookup:** The backend checks if the 8 KB data page containing the row is already in `shared_buffers` (RAM).
2. **Disk Read (if needed):** If it isn't there, the backend reads the page from the physical table file on disk into an empty slot in `shared_buffers`. At this moment, it is a **clean buffer**.

### Step 3: MVCC & Writing the Change (RAM)
1. **MVCC Versioning:** Because PostgreSQL uses **Multi-Version Concurrency Control (MVCC)**, it never overwrites the existing row in place:
   * It finds the old row version and stamps its `xmax` header field with the current **Transaction ID (XID)**, marking it as expired for future transactions.
   * It inserts a brand-new version of the row into free space on the page, stamping its `xmin` field with the current XID.
   * *Why?* Any other user currently running a `SELECT` query with an older XID snapshot still sees the old row cleanly without blocking the `UPDATE`.
2. **WAL Record Generation:** Before modifying the actual data page, the backend writes a description of both changes (the `xmax` mark and the new row) into `wal_buffers` in RAM.
3. **Marking Dirty:** The backend applies the changes to the data page inside `shared_buffers` and flags that buffer as **dirty**.

### Step 4: Committing the Transaction (Durability)
1. **Flush to WAL Disk:** When `COMMIT` runs, the backend forces `wal_buffers` to flush that WAL record straight to the **WAL segment files** on disk (`wal_writer` also does this continuously every 200ms for active data).
2. **Success Returned:** As soon as the WAL write hits disk, PostgreSQL confirms the commit to the application. At this point, the actual table file on disk still holds the old data—only the WAL on disk and the dirty buffer in RAM have the new row.

### Step 5: Background Cleanup & Persistence (Later)
Once the query completes, the background workers take over asynchronously:

* **`checkpointer` / `bgwriter`:** Eventually writes that dirty buffer from `shared_buffers` out to the permanent table file on disk, turning it back into a **clean buffer**.
* **`archiver`:** Once the WAL file fills up, copies it to backup storage before PostgreSQL recycles it.
* **`autovacuum`:** Once no active transactions are old enough to need the expired row (`xmax`), `autovacuum` sweeps the table, deletes that dead row version, and frees up the space for future updates.
* **`logger`:** If the `UPDATE` hit a deadlock, violated a constraint, or exceeded `log_min_duration_statement`, writes the diagnostic details to the server log.

### Summary Flow
`Query` -> `shared_buffers` (Load) -> `wal_buffers` (Log change) -> `shared_buffers` (MVCC update & mark **dirty**) -> `WAL File` (Flush on `COMMIT`) -> `Table File` (Flushed later by **`checkpointer`**) -> Dead row cleaned later by **`autovacuum`**.
