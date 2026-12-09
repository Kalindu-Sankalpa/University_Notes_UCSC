This topic note integrates **Data Governance authority** into every stage of the **Database Life Cycle (DBLC)**, examines **three-level schema abstraction** (Conceptual, Logical, and Physical models), and establishes the formal mathematical foundation of **Relational Algebra** and **Relational Calculus** underlying modern SQL query optimization.

---

# 1. Governance-Driven Database Design & Schema Architecture

Database engineering is not purely technical; every structural decision across the six phases of the **Database Life Cycle (DBLC)** (introduced in [[Introduction to Data Governance and Management]]) requires explicit alignment with organizational **Data Governance** and **Data Management**.

- **Conceptual Analogy:** Constructing an enterprise database parallels civil architectural engineering. A homebuilder relies on conceptual sketches, 3D blueprints, and municipal building codes before pouring concrete; database architects rely on **Data Models** and **Governance Policies** before executing `CREATE TABLE` DDL scripts.
- **The Ecosystem Triad:** **Data Governance** defines rules and accountability; **Data Management** executes technical quality, security, and pipelines; and **Database Design** builds the physical relational structure enforcing those policies natively.

![[dblc_governance_integration_and_schemas.png]]

## 1.1 Embedding Data Governance Across Every DBLC Phase

| DBLC Phase | Core Technical Objectives | Embedded Data Governance Role |
| :--- | :--- | :--- |
| **1. DB Initial Study** | Analyze company situation, problems, scope, entities, relationships, business rules $\rightarrow$ *Requirements Specification Document*. | Ensures requirements conform strictly to corporate privacy charters, access policies, and statutory compliance frameworks. |
| **2. Database Design** | Progress through Requirements Analysis $\rightarrow$ Conceptual $\rightarrow$ Logical $\rightarrow$ Physical $\rightarrow$ Implementation & Optimization. | Establishes formal data ownership, enterprise metadata standards, naming conventions, and data quality thresholds. |
| **3. Implementation & Loading** | Install DBMS, execute DDL creation scripts, import/migrate legacy data, configure integrity constraints and user accounts. | Translates governance frameworks into concrete **RBAC access permissions**, encryption-at-rest policies, and **GDPR / Sri Lanka PDPA** privacy safeguards. |
| **4. Testing & Evaluation** | Test DBMS functionality, tune query execution plans, verify multi-table referential consistency against business rules. | Enforces quantitative validation rules, compliance sign-offs, and verifiable end-to-end **data lineage / traceability**. |
| **5. Operation** | Deploy database into active production; execute continuous transactional access, incremental backups, and runtime monitoring. | Tracks operational change logs, monitors authorized consumption boundaries, and enforces ongoing **data stewardship** accountability. |
| **6. Maintenance & Evolution** | Adapt table schemas to evolving requirements, reorganize fragmented indexes, patch security vulnerabilities, update compliance logic. | Governs schema mutations through strict **change-control workflows** and enforces retention/disposal schedules for archival or certified erasure. |

## 1.2 Data Modeling & Three-Level Schema Abstraction
A **Data Model** is a collection of conceptual tools—usually graphical—that bridges complex real-world problem domains with computer databases by describing data structures, relationships, semantics, and consistency constraints iteratively.

- **1. Conceptual Schema:** Provides a high-level, hardware- and DBMS-independent overview of domain entities and their relationships (e.g., Entity-Relationship Diagrams).
- **2. Logical Schema:** Translates conceptual entities into concrete relational structures tailored to the data model paradigm—defining normalized tables, primary/foreign keys, integrity constraints, and logical views.
- **3. Physical Schema:** Specifies exact low-level storage organization on disk media—including column byte layouts, B-Tree/Hash index structures, partitioning boundaries, and filegroup allocations.

---

# 2. Formal Relational Query Languages: Algebra vs. Calculus

Because the **Relational Model** is rooted in mathematical set theory and first-order predicate logic, data retrieval and manipulation are expressed rigorously through two formal query languages:

| Dimension | Relational Algebra (RA) | Relational Calculus (RC) |
| :--- | :--- | :--- |
| **Language Paradigm** | **Procedural** (*How* to retrieve data) | **Non-Procedural / Declarative** (*What* data to retrieve) |
| **Operational Focus** | Defines an explicit ordered sequence of algebraic operators forming a query execution plan. | Declares logical predicate conditions tuples must satisfy via **Tuple Relational Calculus (TRC)** or **Domain Relational Calculus (DRC)**; DBMS chooses execution strategy. |
| **Intuitive Analogy** | Writing a detailed step-by-step baking recipe. | Simply stating, *"I want a chocolate cake."* |
| **Engineering Role** | Forms the internal algebraic tree used by DBMS **Query Optimizers** to reorder filters and joins for minimal disk I/O. | Directly inspired high-level declarative SQL `SELECT` syntax. |

> [!important] Closure Property of Relational Algebra
> Every Relational Algebra operator accepts one or more **relation instances** (tables) as input and produces a **new relation** as output. Because the output is always a valid relation, operations can be nested recursively into arbitrarily complex expressions (or chained using intermediate assignment arrows `TEMP <- ...`).

![[relational_algebra_operators_and_joins.png]]

---

# 3. Core Unary, Assignment & Set Operations

Relational Algebra divides into fundamental **unary operators** (acting on a single table), **set-theoretic binary operators**, and **derived multi-table operators**.

## 3.1 Fundamental Unary & Assignment Operators

1. **SELECT / RESTRICT ($\sigma$):** Produces a **horizontal subset** containing only tuples satisfying a boolean selection predicate ($=$, $<$, $\le$, $>$, $\ge$, $\ne$ combined via `AND`, `OR`, `NOT`).
   - *Formal Syntax:* $\sigma_{\langle\text{selection condition}\rangle}(R)$
   - *Cascading Property:* Nested selections commute and merge cleanly via conjunction:
     $$\sigma_{c_1}(\sigma_{c_2}(\dots(\sigma_{c_n}(R))\dots)) \equiv \sigma_{c_1 \land c_2 \land \dots \land c_n}(R)$$
   - *Worked Exercise (Company Schema):* Retrieve employees in Department 4 making over $\$25,000$, OR in Department 5 making over $\$30,000$:
     $$\sigma_{(\text{Dno}=4 \land \text{Salary}>25000) \lor (\text{Dno}=5 \land \text{Salary}>30000)}(\text{EMPLOYEE})$$
2. **PROJECT ($\pi$):** Produces a **vertical subset** containing only listed columns in the exact requested sequence, discarding non-listed columns.
   - *Formal Syntax:* $\pi_{\langle\text{attribute list}\rangle}(R)$
   - *Automatic Duplicate Elimination:* Under pure set semantics, projecting non-key attributes (e.g., $\pi_{\text{Sex, Salary}}(\text{EMPLOYEE})$) automatically strips duplicate rows to maintain a valid set relation—equivalent to SQL **`SELECT DISTINCT`**.
3. **RENAME ($\rho$) & Intermediate Assignment ($\leftarrow$):** Renames a relation, its column schema, or both without altering underlying tuple instances. Crucial for disambiguating **self-joins** or aligning join attribute names.
   - *Formal Syntax:* $\rho_{S(B_1, B_2, \dots, B_n)}(R)$, $\rho_S(R)$, or $\rho_{(B_1, \dots, B_n)}(R)$
   - *Chaining via Assignment:* Multi-step transformations improve readability over deep nesting:
     $$\text{TEMP} \leftarrow \sigma_{\text{Dno}=5}(\text{EMPLOYEE})$$
     $$R(\text{First\_name, Last\_name, Salary}) \leftarrow \pi_{\text{Fname, Lname, Salary}}(\text{TEMP})$$

## 3.2 Set-Theoretic Binary Operators ($\cup$, $\cap$, $-$)

> [!warning] Union Compatibility Requirement
> For **Union ($\cup$)**, **Intersection ($\cap$)**, and **Difference ($-$)** between relations $R(A_1, \dots, A_n)$ and $S(B_1, \dots, B_m)$ to be valid, two invariants must hold:
> 1. **Same Arity (Degree):** Both relations must possess the exact same number of attributes ($n = m$).
> 2. **Compatible Domains:** Each positional attribute pair $(A_i, B_i)$ must share compatible data domains (e.g., both strings or both dates).

- **Union ($R \cup S$):** Yields all distinct tuples appearing in $R$, $S$, or both (eliminating duplicates automatically).
  - *Worked Exercise:* Retrieve SSNs of all employees who either work in Dept 5 OR directly supervise someone working in Dept 5:
    $$\text{DEP5\_EMPS} \leftarrow \sigma_{\text{Dno}=5}(\text{EMPLOYEE})$$
    $$\text{RESULT1} \leftarrow \pi_{\text{Ssn}}(\text{DEP5\_EMPS})$$
    $$\text{RESULT2}(\text{Ssn}) \leftarrow \pi_{\text{Super\_ssn}}(\text{DEP5\_EMPS})$$
    $$\text{RESULT} \leftarrow \text{RESULT1} \cup \text{RESULT2}$$
- **Intersection ($R \cap S$):** Yields distinct tuples appearing simultaneously in *both* $R$ and $S$ (derivable as $R - (R - S)$).
- **Set Difference ($R - S$):** Subtracts $S$ from $R$, yielding tuples present in $R$ that are absent from $S$. **Non-commutative:** $R - S \neq S - R$.
  - *Worked Exercise:* Using compatible `(Fn, Ln)` schemas, $\text{STUDENT} - \text{INSTRUCTOR}$ yields students who are not instructors, whereas $\text{INSTRUCTOR} - \text{STUDENT}$ yields instructors who are not students.

## 3.3 Cartesian Product ($\times$)
Combines every row of $R$ with every row of $S$. If $|R| = 6$ rows and $|S| = 3$ rows, $R \times S$ contains $6 \times 3 = 18$ rows and $\text{degree}(R) + \text{degree}(S)$ columns.
- **Operational Role:** Meaningful only when followed immediately by $\sigma$ filtering on matching join keys (e.g., retrieving each female employee's actual dependents via `EMP_DEPENDENTS <- EMPNAMES x DEPENDENT` followed by $\sigma_{\text{Ssn}=\text{Essn}}(\text{EMP\_DEPENDENTS})$).

---

# 4. Derived Multi-Table Operators: Joins ($\bowtie$) & Division ($\div$)

## 4.1 Inner & Outer Join Taxonomy
While a Join is mathematically derivable as a projection/selection over a Cartesian Product, the **Join operator ($\bowtie$)** serves as the core relational workhorse linking normalized tables via shared foreign keys:

$$R \bowtie_{\langle\text{condition}\rangle} S \equiv \sigma_{\langle\text{condition}\rangle}(R \times S)$$

- **1. Theta Join ($R \bowtie_\theta S$):** Joins tuples using any arbitrary comparison operator $\theta \in \{=, <, \le, >, \ge, \ne\}$. Gives full explicit control over column names.
- **2. Equijoin:** A specialized Theta Join restricted strictly to equality ($=$) comparisons. Preserves duplicate join columns (e.g., both `CUSTOMER.AGENT_CODE` and `AGENT.AGENT_CODE` appear in output).
- **3. Natural Join ($R * S$):** Performs implicit equality matching across all columns sharing **identical attribute names**, then automatically projects out duplicate join columns via a 3-stage pipeline (**Step 1:** Product $\rightarrow$ **Step 2:** Equality Select $\rightarrow$ **Step 3:** Project single copy of join columns).
  - *Schema Mismatch Trap:* If `Employee` has `DeptID` and `Department` has `DID`, executing `Employee * Department` fails to join cleanly (degenerating into a Cartesian product!). You must either use an explicit $\theta$-join (`Employee ⋈ Employee.DeptID = Department.DID Department`) or rename one attribute first (`ρ(DeptID <- DID)(Department) * Employee`).
- **4. Outer Joins (Referential Integrity Audits):** Standard Inner Joins discard unmatched tuples silently. Outer joins retain unmatched rows by padding missing attributes with `NULL`:
  - **Left Outer Join ($\text{⟕}$):** Retains all rows from the left relation plus matching rows from the right (e.g., all employees + managed department name if manager, else `NULL`).
  - **Right Outer Join ($\text{⟖}$):** Retains all rows from the right relation plus matching rows from the left.
  - **Full Outer Join ($\text{⟗}$):** Retains all rows from *both* tables, filling non-matching gaps with `NULL` on either side.

| Feature Comparison | Equijoin / Theta Join ($\bowtie$) | Natural Join ($*$) | Outer Joins ($\text{⟕}$, $\text{⟖}$, $\text{⟗}$) |
| :--- | :--- | :--- | :--- |
| **Join Condition Explicit?** | Yes (explicit predicate) | No (auto-matches shared names) | Yes (or natural variant) |
| **Identical Column Names Needed?** | No (`DeptID = DID` works) | **Yes** (must match or $\rho$ rename) | Depends on inner syntax |
| **Duplicate Join Columns Retained?** | **Yes** | **No** (merged cleanly) | Yes (unless natural outer) |
| **Unmatched Rows Preserved?** | Discarded | Discarded | **Preserved** with `NULL` padding |
| **Operational Safety** | High explicit control | Risky if unintended column names match | Ideal for detecting orphan/missing RI records |

## 4.2 The Division Operator ($\div$) — Universal Quantification
The **Division operator** ($R(Z) \div S(Y)$, where $Y \subseteq Z$ and $X = Z - Y$) answers **"for all"** queries—identifying entities in $R$ associated with *every single tuple* in divisor $S$.

- **Worked Exercise (Company Projects):** Retrieve names of employees who work on **all** projects that `'John Smith'` works on:
  $$\text{SMITH} \leftarrow \sigma_{\text{Fname='John'} \land \text{Lname='Smith'}}(\text{EMPLOYEE})$$
  $$\text{SMITH\_PNOS} \leftarrow \pi_{\text{Pno}}(\text{WORKS\_ON} \bowtie_{\text{Essn}=\text{Ssn}} \text{SMITH})$$
  $$\text{SSN\_PNOS} \leftarrow \pi_{\text{Essn, Pno}}(\text{WORKS\_ON})$$
  $$\text{SSNS}(\text{Ssn}) \leftarrow \text{SSN\_PNOS} \div \text{SMITH\_PNOS}$$
  $$\text{RESULT} \leftarrow \pi_{\text{Fname, Lname}}(\text{SSNS} * \text{EMPLOYEE})$$

## 4.3 Translating SQL to Relational Algebra & The "Big 6" of SQL
Complex SQL patterns such as **self-joins** map directly to Rename ($\rho$), Join ($\bowtie$), and Project ($\pi$) expressions:

```sql
-- SQL Self-Join Query (Slide 77): Match each Employee with their Manager's name
SELECT
    E1.EmpName AS Employee,
    E2.EmpName AS Manager
FROM EMPLOYEE AS E1
JOIN EMPLOYEE AS E2
  ON E1.ManagerID = E2.EmpID;
```

- **Equivalent Relational Algebra Expression:**
  $$\pi_{E_1.\text{EmpName},\, E_2.\text{EmpName}}\Big(\rho_{E_1}(\text{EMPLOYEE}) \bowtie_{E_1.\text{ManagerID} = E_2.\text{EmpID}} \rho_{E_2}(\text{EMPLOYEE})\Big)$$

> [!tip] The "Big 6" SQL Clauses Blueprint
> Every standard analytical SQL query composes cleanly around six ordered structural clauses mirroring Relational Algebra evaluation:
> 1. **`SELECT`** (`columnName` — corresponds to Projection $\pi$)
> 2. **`FROM`** (`tableName` — base relations & Joins $\bowtie$)
> 3. **`WHERE`** (`logicalCondition` — row-level Selection $\sigma$)
> 4. **`GROUP BY`** (`columnName` — aggregate grouping)
> 5. **`HAVING`** (`logicalCondition` — post-aggregation group filter)
> 6. **`ORDER BY`** (`columnName` — final result presentation sorting)

---

# Lecture Notes
![[IS2209 - 02. Data Modeling, Database Design and Data Manipulation.pdf]]
