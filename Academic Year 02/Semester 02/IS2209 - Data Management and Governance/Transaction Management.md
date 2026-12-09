This topic note establishes the engineering foundations of **Transaction Management** across multi-user **Transaction Processing Systems (TPS)**—analyzing the **ACID properties**, SQL `COMMIT` / `ROLLBACK` semantics, append-only **Transaction Logs** (`BFIM` and `AFIM`), and the five **concurrency control anomalies** (Lost Update, Dirty Read, Incorrect Summary, Unrepeatable Read, and Phantom Reads).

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

# Lecture Notes
![[IS2209 - 04. Transaction Management.pdf]]
