- **Course Code** : IS2209
- **Course Name** : Data Management and Governance
- **Lecture** : Dr. RAYS Ranasinghe | Ms. Ishani Fonseka
- **Instructors** : Ms. Chathumini (cit@ucsc.cmb.ac.lk) | Mr. Rangana (rmm@ucsc.cmb.ac.lk) | Ms. Ayesha (ays@ucsc.cmb.ac.lk) | Ms. Jayani (jra@ucsc.cmb.ac.lk) | Mr. Sahan (gls@ucsc.cmb.ac.lk) | Ms. Venuka (vsm@ucsc.cmb.ac.lk)

#Lesson-Plan 

> [!important] Goal
> This course aims to provide students with the theoretical foundation and practical skills necessary to manage, secure, and govern data assets effectively. The course integrates advanced database management techniques with organizational data governance principles to ensure data quality, compliance, and ethical use in modern digital environments.

---

# The specific objectives of the module include:

- **Evolution of Data Management:** Explain the evolution of data management and its strategic role in driving enterprise digital transformation.
- **Advanced Database Mechanisms:** Implement advanced database mechanisms such as triggers, stored procedures, views, and indexing.
- **Transaction Management & Query Optimization:** Apply ACID transaction management and query optimization techniques for database performance improvement.
- **Secure & Distributed Databases:** Design secure and distributed database architectures that safeguard integrity and support scalable access.
- **Core Governance Concepts:** Explain core concepts of data governance, including data stewardship, ownership, data lineage, and data quality metrics.
- **Data Governance Frameworks:** Develop and evaluate data governance frameworks aligned with organizational policies and compliance standards.
- **Ethical, Legal & Privacy Considerations:** Assess ethical, privacy, and legal frameworks governing modern information systems and data handling.
- **Tools & Practices for Data Quality & Security:** Apply tools and industry practices to ensure data integrity, robust security controls, and high data quality within organizations.

---

# Topic Covered

1. [[Introduction to Data Governance and Management]]
	- **Strategic Dichotomy:** Differentiating governance authority ("Doing the right thing") from technical execution ("Doing it right").
	- **Data Structures & Career Trajectories:** Classifying structured, semi-structured, and unstructured data alongside technical, governance, and strategic career paths.
	- **Enterprise Data Lifecycle (DLM):** Tracing the 8-stage pipeline from acquisition through OLAP warehousing, Data Lakes, to certified destruction.
	- **Database System Components & DBLC:** The 5 foundational components (Hardware, Software, People, Procedures, Data) and the 6-phase Database Life Cycle.
	- **Modern Data Models & DBaaS:** Comparative evaluation of Relational, Object-Oriented, NoSQL, Vector/Time-Series frontier engines, and Cloud Database-as-a-Service architectures.

2. [[Data Modeling, Database Design & Relational Algebra]]
	- **Governance Across DBLC:** Aligning policy, privacy, metadata ownership, auditability, stewardship, and retention across all six DBLC stages.
	- **Three-Level Schema Abstraction:** Conceptual, Logical, and Physical schema progression alongside the Database Design Process funnel.
	- **Relational Algebra & Calculus:** Procedural operators ($\sigma$, $\pi$, $\rho$, $\cup$, $\cap$, $-$, $\times$, $\bowtie$ Inner/Outer Joins, $\div$ Division) vs. declarative TRC/DRC and SQL's Big 6 clauses.

3. [[Stored Procedures, Triggers, Events & Functions]]
	- **Stored Procedures:** Reusable server-side SQL routines using `IN`/`OUT`/`INOUT` parameters, conditionals, loops, and `ROW_COUNT()` inspection.
	- **Database Triggers & Lifecycle Buffers:** `BEFORE` vs. `AFTER` semantics, `OLD.col` / `NEW.col` mutability guards, salary validation, audit trails, and fee-protection `SIGNAL` blocks.
	- **Events & Functions:** Automated `event_scheduler` cron jobs (`clean_logs`), built-in scalar/aggregate functions, and `DETERMINISTIC` User-Defined Functions (`calc_age`, `Dept_size`).

4. [[Transaction Management]]
	- **Logical Units of Work & ACID:** Atomicity, Consistency preservation, Isolation, and Durability across multi-step Transaction Processing Systems (TPS).
	- **Append-Only Transaction Logs:** `BFIM` (undo) and `AFIM` (redo) log records connected via `PREV`/`NEXT` pointers to guarantee crash recovery across failures.
	- **Concurrency Control Anomalies:** Diagnosing Lost Updates, Dirty Reads (Temporary Updates), Incorrect Summaries, Unrepeatable Reads, and Phantom Reads.
	- **Scheduler Serializability, Locking & 2PL:** Conflict serializability (`read`/`write` conflicts), five-tier lock granularity (DB → Field + escalation), Shared (`S`) / Exclusive (`X`) lock compatibility, Two-Phase Locking (`2PL`), and deadlock guards.
	- **ANSI SQL Isolation Levels:** Trading throughput vs. anomaly prevention across `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`, and `READ ONLY / SNAPSHOT`.

5. [[Fundamentals of Data Governance]]
	- **Value & Compliance Imperative:** Turning data from a storage cost into a trusted asset while avoiding GDPR/FTC/PDPA enforcement fines.
	- **Core Components & Levels:** Policies (*WHAT*), Procedures (*HOW* — anonymization), Roles (*WHO*), Strategic/Tactical/Operational levels, 5-step scalable framework, and continuous improvement.
	- **Operating Models & Accountability:** Centralized, Federated, and Replicated topologies alongside CDO, DPO, Data Owners, Data Stewards, Data Custodians, and Data Users (ABC Hospital case study).
	- **Implementation, Tooling & SL PDPA:** BARC $\le 3$-month iterative pilots, Open-Source Governance Stack (Apache Atlas/OpenMetadata, Ranger, Great Expectations, Airflow/dbt), and Sri Lanka PDPA No. 9 of 2022 Bank Case Study.
