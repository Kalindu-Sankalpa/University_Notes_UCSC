This topic note establishes the engineering foundations of **Transaction Management** across multi-user **Transaction Processing Systems (TPS)**—analyzing the **ACID properties**, SQL `COMMIT` / `ROLLBACK` semantics, append-only **Transaction Logs** (`BFIM` and `AFIM`), the five **concurrency control anomalies**, **DBMS scheduler serializability**, **lock granularity and Shared/Exclusive lock protocols (`2PL`)**, and the **ANSI SQL isolation levels**.

---

# 1. Transaction Processing Systems & Logical Units of Work

Enterprise systems across airline reservations, core banking, credit card gateways, online retail, and stock markets operate as **Transaction Processing Systems (TPS)** supporting hundreds or thousands of concurrent users reading and writing shared database tables simultaneously.

- **Transaction Definition:** A database transaction is a discrete sequence of one or more database operations (`read(X)`, `write(X)`, `INSERT`, `UPDATE`, `DELETE`, `SELECT`) executed as a **single logical unit of work**.
- **All-or-Nothing Execution Invariant:** A transaction must either be **entirely completed** (moving the database cleanly from consistent state $S_1$ to valid state $S_2$) or **entirely aborted**—no half-applied intermediate state is ever acceptable.
- **DBMS Responsibility Boundary:** The DBMS enforces structural consistency, crash recovery, and concurrency isolation; however, validating whether a committed transaction accurately reflects *real-world semantic intent* (e.g., typing $\$1000$ instead of $\$100$) remains the end user's responsibility.
- **Interleaved vs. Parallel Processing:** On single-core systems, multiple transactions execute via **interleaved time-slicing** (CPU context switches between $T_A$ and $T_B$); on multi-core servers, transactions execute in true **parallelism** across separate cores ($\text{CPU}_1, \text{CPU}_2$). Both require strict concurrency scheduling.

## 1.1 Crash Anatomy: Why Partial Execution Breaks Integrity
Consider a multi-step retail credit sale transaction updating five tables concurrently (`INVOICE`, `LINE`, `PRODUCT`, `CUSTOMER`, `ACCT_TRANSACTION`):

```sql
-- LOGICAL UNIT OF WORK: Retail Credit Sale Transaction
BEGIN TRANSACTION;

INSERT INTO INVOICE VALUES (1009, 10016, '16-Dec-2025', 256.99, 20.56, 277.55, 'cred', 0.00, 277.55);
INSERT INTO LINE VALUES (1009, 1, '89-WRE-Q', 1, 256.99, 256.99);
UPDATE PRODUCT SET PROD_QOH = PROD_QOH - 1 WHERE PROD_CODE = '89-WRE-Q';

-- [!! HARDWARE / DB FAILURE OCCURS HERE !!]
-- Without atomic transaction rollback, inventory decreases & invoice exists,
-- yet Customer 10016 balance remains unpaid!

UPDATE CUSTOMER SET CUST_BALANCE = CUST_BALANCE + 277.55 WHERE CUST_NUMBER = 10016;
INSERT INTO ACCT_TRANSACTION VALUES (10007, '16-Dec-25', 10016, 'charge', 277.55);

COMMIT;
```

---

# 2. The ACID Properties & SQL Transaction Boundaries

Every enterprise relational DBMS enforces reliability through four canonical **ACID guarantees**:

![[acid_properties_and_transaction_log_wal.png]]

- **1. Atomicity:** Guarantees all operations within a transaction succeed together or roll back completely—aborted transactions leave zero residual traces.
- **2. Consistency Preservation:** Ensures any un-interfered transaction transitions the database from one state satisfying all integrity constraints (primary keys, foreign keys, `CHECK` constraints) to another valid state.
- **3. Isolation:** Shields concurrent transactions so each behaves as though executing sequentially alone—intermediate data modified by an uncommitted transaction remains invisible to other active transactions.
- **4. Durability (Permanency):** Guarantees that once a transaction successfully executes `COMMIT`, its modifications persist permanently on non-volatile storage regardless of immediate power failures or OS crashes.

## 2.1 Four Transaction Termination Events in SQL
In SQL, an active transaction progresses through statements until encountering one of four explicit or implicit boundary events:
1. **Explicit `COMMIT` Statement:** Permanently records all buffered mutations into the database and closes the transaction cleanly.
2. **Explicit `ROLLBACK` Statement:** Aborts all uncommitted changes and restores affected rows to their prior consistent state.
3. **Normal Program Termination:** Reaches end-of-session cleanly after explicit transaction statements without errors (acts equivalently to `COMMIT` under implicit transaction modes).
4. **Abnormal Termination / Crash:** Client disconnect, constraint panic, or server power outage forces the recovery manager to abort pending work cleanly (acts equivalently to `ROLLBACK`).

---

# 3. The Append-Only Transaction Log (`BFIM` & `AFIM`)

To enforce Atomicity and Durability across crashes without halting disk writes, the DBMS maintains an **append-only sequential Transaction Log** recording every database mutation in exact chronological order *before* acknowledging commits.

## 3.1 Canonical Log Record Formats
- **`[start_transaction, T]`:** Marks entry of transaction $T$ into the execution schedule.
- **`[write_item, T, X, old_value, new_value]`:** Captures both the **BeFore Image (`BFIM`)** and **AFter Image (`AFIM`)** of item $X$ modified by $T$.
- **`[read_item, T, X]`:** Logs read operations when needed by strict concurrency trackers (often omitted to minimize I/O overhead).
- **`[end_transaction, T]` / `[commit, T]`:** Certifies durable completion; recovery manager uses `AFIM` values to **REDO** committed updates lost from volatile RAM buffers during a crash.
- **`[abort, T]`:** Marks failed transactions; recovery manager follows backward pointers (`Back P` / `PREV PTR`) applying `BFIM` values to **UNDO** partial uncommitted mutations.

| `TRL_ID` | `TRX_NUM` | `PREV PTR` | `NEXT PTR` | `OPERATION` | `TABLE` | `ROW ID` | `ATTRIBUTE` | `BEFORE VALUE` (`BFIM`) | `AFTER VALUE` (`AFIM`) |
| :---: | :---: | :---: | :---: | :--- | :--- | :---: | :--- | :---: | :---: |
| 341 | 101 | `Null` | 352 | `START` | — | — | — | — | — |
| 352 | 101 | 341 | 363 | `UPDATE` | `PRODUCT` | `1558-QW1` | `PROD_QOH` | `25` | `23` |
| 363 | 101 | 352 | 365 | `UPDATE` | `CUSTOMER` | `10011` | `CUST_BALANCE` | `525.75` | `615.73` |
| 365 | 101 | 363 | `Null` | `COMMIT` | — | — | — | — | — |

> [!tip] Bidirectional Transaction Chains
> Notice how `PREV PTR` (`Back P`) and `NEXT PTR` (`Next P`) weave every log entry belonging to the same `TRX_NUM` into a doubly linked list. When rolling back an aborted transaction (`TRX 101`), the recovery engine simply traverses backward from the latest entry restoring `BFIM` values (`25`, `525.75`) in $O(k)$ time without scanning unrelated transactions!

---

# 4. Five Concurrency Control Anomalies

When multi-user transactions run concurrently without strict **Isolation** (locking or MVCC), interleaved read/write sequences trigger five classic corruption anomalies:

![[concurrency_anomalies_execution_timelines.png]]

## 4.1 Anomaly Breakdown & Worked Traces

1. **The Lost Update Problem:** Two concurrent transactions read the same initial value and both compute updates independently; the second commit silently overwrites the first.
   - *Trace:* Initial `PROD_QOH = 100`. $T_1$ purchases $+100$ units; $T_2$ sells $-30$ units. If $T_1$ reads `100` $\rightarrow$ $T_2$ reads `100` $\rightarrow$ $T_1$ writes `200` $\rightarrow$ $T_2$ writes `70`, $T_1$'s $+100$ purchase vanishes permanently!
2. **Temporary Update (Dirty Read) Problem:** Transaction $T_1$ writes an uncommitted value (`X = 75`); concurrent transaction $T_2$ reads that **dirty data** before $T_1$ encounters an error and executes `ROLLBACK`. $T_2$ proceeds and commits based on invalid data that never existed persistently.
   - *Quiz Check:* Given concurrent statements ($T_1$: `Update Students set GPA = 1.1*GPA where marks>90`, $T_2$: `Select GPA from Student where sid=123`, $T_3$: `Update Student set marks=94 where sid=234`), **Dirty Reads** occur whenever $T_2$ reads Student 123's boosted GPA after $T_1$ updates it but *before* $T_1$ commits (or rolls back), or if $T_1$ observes $T_3$'s uncommitted `marks=94` update!
3. **The Incorrect Summary Problem:** While transaction $T_1$ transfers $N=5$ from $X=80$ to $Y=100$, analytical aggregate transaction $T_3$ computes `SUM = A + X + Y`, reading $X=75$ (*after* $T_1$ subtracts 5) and $Y=100$ (*before* $T_1$ adds 5)—producing a permanent discrepancy of $-5$.
4. **The Unrepeatable Read Problem:** Transaction $T_1$ reads item $X=80$ twice within the same transaction boundary. Between the two reads, $T_2$ updates $X=75$ and commits, causing $T_1$ to observe two different values for an identical single-row query.
5. **Phantom Reads (Range Query Anomaly):** Transaction $T_1$ reads a set of rows matching a search predicate (e.g., `WHERE salary > 50000`). Concurrent transaction $T_2$ inserts (or updates) a new row satisfying that predicate and commits. Re-executing the identical predicate query inside $T_1$ surfaces a newly materialized **"phantom" row** absent in the initial pass.

| Concurrency Anomaly | Core Failure Mechanism | Affected SQL Scope | Primary Resolution Guard (SQL Isolation) |
| :--- | :--- | :--- | :--- |
| **Lost Update** | Blind second `WRITE` overwrites first `WRITE` | Single row mutation | Exclusive write locks / Optimistic CAS versioning |
| **Dirty Read (Temporary Update)** | Reading uncommitted modification later rolled back | Uncommitted row read | `READ COMMITTED` isolation level or higher |
| **Incorrect Summary** | Aggregate scans half-updated transfer window | Multi-row aggregation (`SUM`, `AVG`) | Snapshot isolation (`REPEATABLE READ` / Two-Phase Locking) |
| **Unrepeatable Read** | Existing row value changes between two reads in $T_1$ | Repeated single-row `SELECT` | `REPEATABLE READ` (MVCC snapshot or shared read locks) |
| **Phantom Read** | Newly inserted/updated matching rows appear mid-scan | Predicate/Range `WHERE` queries | `SERIALIZABLE` (Predicate / Range Next-Key Locks) |

---

# 5. Concurrency Control, Schedulers & Lock Granularity

Coordinating the simultaneous execution of concurrent transactions in a shared multi-user DBMS without violating database consistency is the domain of **concurrency control**. Even a single transaction updates multiple tables sequentially (leaving the database in a *temporary internal state of inconsistency* between statements), so interleaved schedules must be strictly orchestrated.

## 5.1 The DBMS Scheduler & Conflict Serializability
- **Scheduler Responsibility:** A specialized DBMS component that interleaves `read(X)` and `write(X)` operations across concurrent transactions ($T_1, T_2, T_3, \dots$) to maximize CPU and disk I/O utilization while preserving **serializability**.
- **Serializable Schedule:** An interleaved execution schedule is **serializable** if it guarantees the exact same final database state as *some* sequential (serial) execution order (e.g., $T_1 \rightarrow T_2$ or $T_2 \rightarrow T_1$), even though operations overlapped in wall-clock time. Note that *not all arbitrary concurrent schedules are serializable*.
- **Conflicting Database Operations:** Two operations from different transactions conflict if and only if they access the **same database item $X$** and **at least one of them is a `WRITE` operation**:
  - `read(X)` and `read(X)` $\rightarrow$ **No conflict** (read-only operations commute freely).
  - `read(X)` and `write(X)` $\rightarrow$ **Conflict** (read-write / write-read order changes observed values).
  - `write(X)` and `write(X)` $\rightarrow$ **Conflict** (write-write order determines final surviving value).
- **Primary Scheduler Algorithms:** Schedulers enforce serializability using **Locking Protocols** (pessimistic concurrency control) or **Timestamping Methods** (ordering transactions deterministically by arrival time).

## 5.2 Locking & Five-Tier Lock Granularity
A **lock** guarantees controlled access to a database resource for an active transaction, managed transparently by the DBMS **Lock Manager** (`lock` / `unlock` tracking). **Lock Granularity** defines the physical or logical scope of each lock along a concurrency-vs.-overhead spectrum:

![[locking_granularity_and_compatibility.png]]

| Lock Granularity | Lock Scope | Operational Use Cases | Concurrency vs. Overhead Trade-off |
| :--- | :--- | :--- | :--- |
| **Database Level** | Entire database locked exclusively | Full cold backups, major schema migrations, massive cross-table batch runs | **Lowest concurrency**; near-zero lock tracking overhead |
| **Table Level** | Entire relation locked | Bulk table updates, `ALTER TABLE`, `CREATE INDEX`, preventing exhausting lock pool | **Low concurrency**; blocks unrelated rows in the same table |
| **Page Level** | Fixed-size disk block / page (e.g., $4\text{ KB}$–$16\text{ KB}$) | Standard multi-user buffer pool target balancing contention and metadata cost | **Moderate-high concurrency**; affects sibling tuples co-located on the same page |
| **Row (Tuple) Level** | Individual record locked | High-throughput OLTP workloads (MySQL InnoDB, PostgreSQL row locks) | **High concurrency**, **high lock manager memory & CPU overhead** |
| **Field (Attribute) Level** | Single column cell of one row | Theoretical maximum concurrency where disjoint columns update independently | **Highest overhead**; rarely implemented in general-purpose RDBMS engines |

> [!tip] Automatic Lock Escalation
> Because row-level locks consume significant memory in the Lock Manager table, modern RDBMS engines (such as SQL Server) perform **automatic lock escalation**: when a single session accumulates thousands of row locks on the same page or table, the engine transparently promotes them into coarser **Page-level** or **Table-level** locks to protect memory stability.

---

# 6. Lock Modes, Worked Inventory Guard & Two-Phase Locking (2PL)

## 6.1 Binary Locks vs. Shared (`S`) and Exclusive (`X`) Locks
- **Binary Locks (`0` / `1`):** A simplistic lock with only two states—*locked (`1`)* or *unlocked (`0`)*. Because a binary lock prevents **two transactions from even reading the same object concurrently** (despite reads never causing concurrency anomalies), it is far too restrictive for production systems.
- **Shared Lock (`S-Lock` / Read Lock):** Acquired on read operations (`SELECT ... FOR SHARE` or `LOCK IN SHARE MODE`). **Multiple transactions can hold an S-lock simultaneously** on the same row, maximizing read parallelism while blocking writes.
- **Exclusive Lock (`X-Lock` / Write Lock):** Acquired on mutations (`UPDATE`, `DELETE`, `INSERT`) or explicit pessimistic intent reads (`SELECT ... FOR UPDATE`). **At most one transaction can hold an X-lock** on a row, blocking both `S` and `X` requests until `COMMIT` or `ROLLBACK`.

| Existing Lock Held \ Requested Lock | Shared Lock (`S`) — Read | Exclusive Lock (`X`) — Write |
| :--- | :--- | :--- |
| **No Lock** | **Granted** | **Granted** |
| **Shared Lock (`S`)** | **Granted** (Multiple readers allowed concurrently) | **Blocked / Waits** (Cannot mutate while readers hold `S`) |
| **Exclusive Lock (`X`)** | **Blocked / Waits** (Cannot read uncommitted dirty state) | **Blocked / Waits** (Single writer rule enforced) |

## 6.2 Worked Trace: `salesco` Lost-Update Stock Guard
Consider product `'13-Q2/P2'` in `PRODUCT` with current `P_QOH = 10` (`Quantity on Hand`). Cashier A ($T_1$) attempts to sell $6$ units while Cashier B ($T_2$) simultaneously attempts to sell $7$ units. Using `SELECT ... FOR UPDATE` acquires an **Exclusive (`X`) Lock** cleanly preventing negative inventory:

```sql
-- T1 (Cashier A) and T2 (Cashier B) protect P_QOH = 10 via pessimistic X-Locks
-- Step t1-t2: T1 acquires X-Lock first
BEGIN TRANSACTION;
SELECT P_QOH FROM PRODUCT WHERE P_CODE = '13-Q2/P2' FOR UPDATE; -- Reads 10 (10 >= 6 valid)

-- Step t3: T2 executes SELECT ... FOR UPDATE on '13-Q2/P2' -> BLOCKED waiting for T1
-- Step t4-t6: T1 updates stock and commits, releasing its X-Lock
UPDATE PRODUCT SET P_QOH = P_QOH - 6 WHERE P_CODE = '13-Q2/P2'; -- P_QOH -> 4
INSERT INTO INVOICE ...;
INSERT INTO LINE ...;
COMMIT;

-- Step t7-t8: T2 acquires X-Lock, reads committed P_QOH = 4 (4 >= 7 FAILS!)
ROLLBACK; -- Safely aborts & alerts Cashier B: Insufficient stock
```

## 6.3 Why Locks Alone Fail: Nonserializability, Two-Phase Locking (`2PL`) & Deadlocks
Simply wrapping reads and writes with `read_lock` / `write_lock` **does not guarantee serializability** if transactions release locks early!

![[serializability_2pl_and_isolation_levels.png]]

- **Early-Unlock Counterexample ($X=20, Y=30$):** Suppose $T_1$ executes `X := X + Y` and $T_2$ executes `Y := X + Y`:
  - Serial schedule $T_1 \rightarrow T_2$ yields **$X=50, Y=80$**.
  - Serial schedule $T_2 \rightarrow T_1$ yields **$X=70, Y=50$**.
  - If $T_1$ runs `read_lock(Y); read(Y); unlock(Y);` *before* acquiring `write_lock(X)`, and $T_2$ similarly unlocks $X$ early, an interleaved schedule $S$ finishes with **$X=50, Y=50$**—matching *neither* valid serial outcome (**nonserializable**).
- **Two-Phase Locking (`2PL`) Protocol:** Guarantees conflict-serializability by partitioning every transaction's lock lifecycle into two strict phases:
  1. **Growing Phase:** A transaction may acquire new locks (`S` or `X`, or upgrade `S` $\rightarrow$ `X`), but **cannot release any lock**.
  2. **Shrinking Phase:** Once the transaction releases its first lock (typically at `COMMIT`/`ROLLBACK` in *Strict 2PL*), it **cannot acquire any new locks**.
- **Two Fundamental Problems with Locks:**
  1. **Non-serializable schedules** $\rightarrow$ Solved strictly by **Two-Phase Locking (`2PL`)**.
  2. **Deadlocks** $\rightarrow$ `2PL` **does NOT prevent deadlocks** (e.g., $T_1$ locks $Y$ and waits for $X$ while $T_2$ locks $X$ and waits for $Y$). Deadlocks require dedicated **Deadlock Detection** (wait-for graph cycles + victim rollback), **Prevention** (wait-die / wound-wait timestamps), or **Avoidance** mechanisms.

---

# 7. ANSI SQL Isolation Levels & Snapshot Semantics

The **American National Standards Institute (ANSI)** defines four standard SQL **Isolation Levels** allowing engineers to trade strict concurrency isolation against higher multi-user throughput. In addition, engines like Oracle and SQL Server provide non-blocking **Snapshot / Read Only** isolation.

| Isolation Level | Dirty Read Allowed? | Nonrepeatable Read Allowed? | Phantom Read Allowed? | Restrictiveness & Operational Semantics |
| :--- | :---: | :---: | :---: | :--- |
| **`READ UNCOMMITTED`** | **Yes** | **Yes** | **Yes** | **Least restrictive:** Transaction can read uncommitted ("dirty") mutations; maximum throughput, lowest safety |
| **`READ COMMITTED`** | **No** | **Yes** | **Yes** | Blocks dirty reads by exposing only committed values; default in PostgreSQL, Oracle, and SQL Server |
| **`REPEATABLE READ`** | **No** | **No** | **Yes** *(ANSI)* | Guarantees identical row reads within the transaction; MySQL InnoDB default (blocks phantoms via Next-Key locks) |
| **`SERIALIZABLE`** | **No** | **No** | **No** | **Most restrictive:** Produces outcomes strictly equivalent to some serial order; blocks dirty, unrepeatable, and phantom reads |
| **`READ ONLY / SNAPSHOT`** *(Oracle / SQL Server)* | **No** | **No** | **No** | Transaction reads a consistent snapshot committed at transaction start without writers blocking readers |

---

# Lecture Notes
![[IS2209 - 04. Transaction Management.pdf]]
