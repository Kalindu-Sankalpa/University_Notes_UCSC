This topic note details **server-side database programmability** in SQL/MySQL—covering parameterized **Stored Procedures** with procedural control flow, row-level **Database Triggers** (`BEFORE`/`AFTER` with `OLD` and `NEW` buffers), **Scheduled Database Events**, and deterministic **Built-in and User-Defined Functions (UDFs)**.

---

# 1. Database Programmability Overview

**Database Programmability** refers to embedding reusable procedural SQL business logic directly inside the database engine rather than duplicating validation, auditing, or batch workflows across multiple external client applications.

- **Core Four Constructs:** **Stored Procedures**, **Database Triggers**, **Database Events**, and **User-Defined Functions (UDFs)** (complemented by Views).
- **Architectural Value Proposition:** Centralizes enterprise integrity rules, minimizes round-trip network latency between app servers and DBMS storage, enforces uniform audit logging regardless of entry point, and protects sensitive schema logic behind execution privileges.

![[db_programmability_comparison_matrix.png]]

| Feature Dimension | Stored Procedures | Database Triggers | Database Events | User-Defined Functions (UDFs) |
| :--- | :--- | :--- | :--- | :--- |
| **Invocation Mode** | Explicit call (`CALL proc()`) | Automatic on table DML (`INSERT`/`UPDATE`/`DELETE`) | Automatic on clock schedule (`AT` / `EVERY`) | Inline call inside SQL expressions (`SELECT`, `WHERE`) |
| **Parameters** | `IN`, `OUT`, `INOUT` | None | None | Input parameters only (`IN`) |
| **Return Value** | Optional (`OUT` vars or result sets) | None | None | **Mandatory single scalar value** |
| **Table Mutation?** | **Yes** (`INSERT`/`UPDATE`/`DELETE`) | **Yes** (except mutating target row in `AFTER`) | **Yes** (can also call procedures) | **No** (prohibited in MySQL functions) |
| **Scope Level** | Schema / Database-level routine | Bound strictly to a specific table | Schema / Database-wide background job | Schema / Expression evaluation utility |

---

# 2. Stored Procedures

A **Stored Procedure** is a precompiled block of SQL statements stored inside the database catalog and executed on demand as a single logical unit.

- **Syntax Mechanics:** Changing the command-line terminator via `DELIMITER //` prevents premature statement parsing at internal semicolons (`;`) inside the `BEGIN ... END` compound body.
- **Parameter Direction Modes:**
  - **`IN`:** Passes an input argument into the procedure (read-only copy; default mode).
  - **`OUT`:** Returns an output result back to a caller's session variable (e.g., `CALL countCustomers(@y);`).
  - **`INOUT`:** Passes an initialized variable into the procedure, modifies it in place, and returns the updated value.
- **Control Flow Primitives:** Supports local variables (`DECLARE total INT DEFAULT 0;`), multi-branch conditionals (`IF ... THEN ... ELSEIF ... ELSE ... END IF;`), pre-tested **`WHILE ... DO ... END WHILE;`** loops, and post-tested **`REPEAT ... UNTIL ... END REPEAT;`** loops.

```sql
-- STORED PROCEDURE WORKFLOW: Updating Attendance & Detecting Mutation via ROW_COUNT()
DELIMITER //

CREATE PROCEDURE updateAttendance(
    IN  sid     INT,
    IN  subject VARCHAR(30),
    OUT msg     VARCHAR(50)
)
BEGIN
    UPDATE attendance
    SET count = count + 1
    WHERE student_id = sid AND subject_name = subject;

    -- Built-in ROW_COUNT() inspects rows modified by the immediately preceding DML statement
    IF ROW_COUNT() > 0 THEN
        SET msg = 'Attendance updated';
    ELSE
        SET msg = 'No record found';
    END IF;
END //

DELIMITER ;

-- Execution using session variable @m for OUT parameter
CALL updateAttendance(5, 'DBMS', @m);
SELECT @m;
```

---

# 3. Database Triggers & Row State Buffers

A **Database Trigger** is a specialized stored program bound to a base table (or view in certain DBMSs) that **fires automatically without explicit user invocation** whenever a specified Data Manipulation Language (`INSERT`, `UPDATE`, `DELETE`) event occurs.

![[triggers_lifecycle_and_old_new_matrix.png]]

## 3.1 Timing, Granularity & The `OLD` / `NEW` Buffer Rules
- **Row-Level vs. Statement-Level:** A `FOR EACH ROW` trigger executes once per affected tuple (supported natively in MySQL), whereas statement-level triggers (supported in PostgreSQL/Oracle via `FOR EACH STATEMENT`) execute once per entire SQL query regardless of row count.
- **Timing Dichotomy:**
  - **`BEFORE` Triggers:** Execute *prior* to writing changes to disk. Ideal for validating constraints, normalizing/clamping invalid values (`SET NEW.salary = 0;`), or aborting unauthorized deletions.
  - **`AFTER` Triggers:** Execute *after* the database write succeeds. Because the row is already persisted, **`NEW` columns are strictly READ-ONLY inside `AFTER` triggers**—attempting `SET NEW.col = ...` raises a MySQL compile error! Used exclusively for immutable audit logs, history tables, and cascading downstream updates.

> [!important] Complete `OLD.column` vs. `NEW.column` Availability Matrix
> | Triggering DML Event | `OLD.column` (Pre-Mutation Tuple) | `NEW.column` (Post-Mutation Tuple) | Primary Governance & Engineering Purpose |
> | :--- | :--- | :--- | :--- |
> | **`INSERT`** | **Not Available** (no prior row exists) | **Available** (incoming values) | `BEFORE`: Validate/sanitize input; `AFTER`: Log registration or mirror VIP row |
> | **`UPDATE`** | **Available** (values before update) | **Available** (updated values) | `BEFORE`: Enforce monotonic timestamps; `AFTER`: Record `old_price -> new_price` audit history |
> | **`DELETE`** | **Available** (values being removed) | **Not Available** (no new row created) | `BEFORE`: Block illegal deletes; `AFTER`: Soft-delete / archive deleted rows |

## 3.2 Production Validation, Auditing & Exception Guardrails

```sql
-- 1. BEFORE INSERT: Enforcing Non-Negative Salary Invariant
DELIMITER //
CREATE TRIGGER check_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF NEW.salary < 0 THEN
        SET NEW.salary = 0;  -- Legal ONLY in BEFORE triggers!
    END IF;
END //
DELIMITER ;

-- 2. BEFORE DELETE: Governance Guard Preventing Deletion of Student with Unpaid Fees
DELIMITER //
CREATE TRIGGER prevent_unpaid_student_delete
BEFORE DELETE ON students
FOR EACH ROW
BEGIN
    IF OLD.unpaid_balance > 0 THEN
        -- Aborts DML operation atomically with custom SQLSTATE error
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Cannot delete student record with outstanding unpaid fees.';
    END IF;
END //
DELIMITER ;

-- 3. AFTER UPDATE & AFTER DELETE: Audit Trail & Archiving
DELIMITER //
CREATE TRIGGER track_price_change
AFTER UPDATE ON products
FOR EACH ROW
BEGIN
    INSERT INTO product_history(pid, old_price, new_price, changed_at)
    VALUES (OLD.pid, OLD.price, NEW.price, NOW());
END //
DELIMITER ;
```

---

# 4. Scheduled Database Events

A **Database Event** is a temporal background task that executes SQL blocks or Stored Procedures automatically at a specified timestamp (`AT`) or recurring cadence (`EVERY`), eliminating brittle external `cron` scripts and ensuring maintenance runs even if application servers go offline.

- **Enabling the Daemon:** MySQL requires activating the background scheduler thread globally: `SET GLOBAL event_scheduler = ON;`
- **Lifecycle Management:** Inspect active jobs (`SHOW EVENTS;`), temporarily pause (`ALTER EVENT clean_logs DISABLE;`), resume (`ENABLE`), or permanently remove (`DROP EVENT clean_logs;`).
- **Triggers vs. Events:** Triggers respond reactively to synchronous *data mutations* on a single table; Events respond proactively to *wall-clock time* across the database (ideal for nightly archiving, expiring temporary accounts, recalculating monthly summary tables, and purging logs older than retention limits).

```sql
-- RECURRING RETENTION CLEANUP EVENT: GDPR/PDPA Automated 60-Day Log Pruning
CREATE EVENT clean_logs
ON SCHEDULE EVERY 1 DAY
DO
    DELETE FROM login_logs
    WHERE created_at < NOW() - INTERVAL 60 DAY;

-- ONE-TIME SCHEDULED EVENT: Deactivate Temporary Accounts at Midnight
CREATE EVENT deactivate_temp
ON SCHEDULE AT '2025-12-10 00:00:00'
DO
    UPDATE users SET status = 'inactive' WHERE type = 'temp';
```

---

# 5. Built-In SQL Functions & User-Defined Functions (UDFs)

Database functions accept parameters, perform deterministic calculations, string/date decompositions, or aggregations, and return **exactly one scalar value** usable inline inside `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, and `ORDER BY` clauses.

- **Built-In Functional Categories:**
  - *Aggregate:* `MIN()`, `MAX()`, `AVG()`, `SUM()`, `COUNT()`.
  - *Control Flow:* `IF(cond, t_val, f_val)`, `IFNULL(col, fallback)`, multi-branch `CASE WHEN ... THEN ... ELSE ... END`.
  - *Date & Time:* `NOW()`, `CURDATE()`, `CURTIME()`, `DATEDIFF(d1, d2)`, `TIMESTAMPDIFF(UNIT, d1, d2)`, `DATE_FORMAT(dt, '%Y-%m-%d')`.
  - *String Manipulation:* `CONCAT()`, `LENGTH()`, `LOWER()`, `UPPER()`, `SUBSTRING()`, `TRIM()`.
- **User-Defined Functions (UDFs):** Developer-authored scalar routines marked `DETERMINISTIC` (yielding identical outputs for identical inputs) when no side effects or non-deterministic table writes occur.

```sql
-- 1. BUILT-IN CASE & STRING PROJECTION
SELECT INV_NUMBER,
       CASE
           WHEN LINE_PRICE > 20 THEN 'High'
           WHEN LINE_PRICE > 10 THEN 'Medium'
           ELSE 'Low'
       END AS price_category
FROM line;

-- 2. USER-DEFINED FUNCTION: Calculate Exact Age & Classify Department Size
DELIMITER //
CREATE FUNCTION calc_age(dob DATE)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, dob, CURDATE());
END //

CREATE FUNCTION Dept_size(deptno INT)
RETURNS VARCHAR(7)
READS SQL DATA
BEGIN
    DECLARE No_of_emps INT;
    SELECT COUNT(*) INTO No_of_emps FROM EMPLOYEE WHERE Dno = deptno;
    IF No_of_emps > 100 THEN RETURN 'HUGE';
    ELSEIF No_of_emps > 25 THEN RETURN 'LARGE';
    ELSEIF No_of_emps > 10 THEN RETURN 'MEDIUM';
    ELSE RETURN 'SMALL';
    END IF;
END //
DELIMITER ;

-- Invoked seamlessly inside standard SQL queries
SELECT name, calc_age(dob) AS age FROM students WHERE calc_age(dob) >= 21;
```

---

# Lecture Notes
![[IS2209 - 03. Stored Procedures, Triggers, Events and Functions.pdf]]
