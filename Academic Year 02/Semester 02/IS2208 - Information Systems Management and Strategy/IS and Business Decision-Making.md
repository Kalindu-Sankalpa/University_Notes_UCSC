This topic note covers managerial decision-making using Information Systems, classifying decisions across the Gorry–Scott Morton structure-by-level matrix, applying Herbert Simon's four-phase decision model, comparing TPS, MIS, DSS, EIS, and Business Intelligence (OLTP vs. OLAP and analytics maturity), and operationalizing Knowledge Management via Nonaka and Takeuchi's SECI spiral.

---

# 1. Business Decision-Making & Classification Frameworks

**Business decision-making** is the core managerial activity of selecting a course of action among competing alternatives. While high-quality information does not guarantee a flawless decision, incomplete, delayed, or inaccurate information makes poor decisions virtually certain.

## 1.1 Decision Taxonomy by Structure

- **Structured Decisions:** Routine, repetitive, and governed by explicit, deterministic rules; ideal candidates for full algorithmic automation (e.g., triggering a purchase order when inventory drops below the reorder threshold, or calculating student GPA).
- **Semi-Structured Decisions:** Combine deterministic analytical rules with human managerial judgment; best supported interactively by a Decision Support System (e.g., approving an SME working-capital loan or scheduling factory production).
- **Unstructured Decisions:** Novel, complex, and non-routine choices lacking any pre-defined procedure, relying heavily on executive experience and external intelligence (e.g., entering a new international market or launching a disruptive digital product).

## 1.2 The Gorry & Scott Morton Matrix (Structure $\times$ Level)

| Organisational Level | Structured (Rule-Based) | Semi-Structured (Hybrid) | Unstructured (Judgment-Led) |
| :--- | :--- | :--- | :--- |
| **Strategic** | Major capital budget sign-off. | Mergers & acquisitions valuation modeling. | Entering new markets; launching novel product lines. |
| **Tactical** | Monthly budget variance analysis. | Production scheduling; dynamic pricing; SME loan approval. | Hiring a senior executive; restructuring a division. |
| **Operational** | Payroll runs; order entry; automated stock reorder. | Store-level inventory allocation across branches. | Resolving an unprecedented, escalated customer complaint. |

> [!important] The Diagonal Pattern in IS Support
> Moving upward and to the right in the Gorry–Scott Morton grid shifts decisions from **rule-based automation (TPS)** toward **human judgment supported by interactive models (DSS), integrated analytics (BI), and executive summaries (EIS)**.

---

# 2. Herbert Simon's Decision-Making Model & Data-Driven Balance

Herbert Simon (1960) formalized managerial problem-solving into three foundational cognitive stages, later extended in modern IS practice with a fourth execution and monitoring stage:

![Decision Structure Grid, Simon's Model, BI Pipeline & SECI Spiral](Images/decision_matrix_and_bi_pipeline.png)

## 2.1 Four Phases & Corresponding IS Support

1. **Intelligence:** Scanning internal and external environments to identify problems or emerging opportunities via exception reports, KPI dashboards, and anomaly alerts.
2. **Design:** Formulating, modeling, and simulating alternative courses of action using DSS optimization, forecasting, and *what-if* scenario analysis.
3. **Choice:** Evaluating modeled alternatives against decision criteria (NPV, risk, strategic fit) using weighted scoring models and executive reports to commit to one option.
4. **Implementation & Monitoring:** Executing the selected option and continuously tracking actual KPIs against targets using BI dashboards and operational reports.

### Worked Case: Commercial Bank Evaluating a New Branch in Kurunegala

| Simon Phase | Managerial Activity | Information System Used |
| :--- | :--- | :--- |
| **1. Intelligence** | Detect surging digital account openings originating from Kurunegala. | BI dashboard & CRM geographic analytics. |
| **2. Design** | Model financial viability of three formats: full branch, kiosk, or agent banking. | DSS with demand forecasting and cost models. |
| **3. Choice** | Compare Net Present Value (NPV), operational risk, and strategic fit; Board approves. | Weighted scoring model & executive briefing packs. |
| **4. Implement** | Track post-launch deposits, footfall, and loan origination against monthly targets. | BI performance dashboards & core banking reports. |

## 2.2 Intuition-Led vs. Data-Driven Decision-Making

- **Intuition-Led Judgment:** Fast and indispensable for novel, unstructured strategic choices, yet vulnerable to cognitive bias and difficult to audit or defend to stakeholders.
- **Data-Driven Evidence:** Testable, transparent, and auditable across teams, but entirely constrained by underlying data quality and organizational analytical literacy.
- **Best Practice Synthesis:** **Data informs managerial judgment—it does not replace it.** Executives combine empirical evidence with domain context.

---

# 3. Decision Support Systems (DSS) & Enterprise IS Portfolio

## 3.1 Anatomy & Taxonomy of Decision Support Systems

A **Decision Support System (DSS)** is an interactive computer-based system that integrates data, analytical models, and user-friendly dialogue interfaces to assist managers with semi-structured and unstructured decisions (e.g., *"If diesel prices rise $15\%$, how does delivery cost per order change?"*).

- **Four Core DSS Components:**
  - **Data Management:** Internal operational extracts and external market datasets, typically consolidated in a data warehouse.
  - **Model Management:** Financial, statistical, optimization, and Monte Carlo simulation engines.
  - **User Interface:** Interactive query and visualization dialogue enabling *what-if*, goal-seeking, and sensitivity analysis.
  - **Knowledge Base (Advanced DSS):** Rule engines or machine learning models that suggest options and explain reasoning.

| DSS Archetype (Power, 2002) | Primary Driver | Representative Enterprise Example |
| :--- | :--- | :--- |
| **Model-Driven** | Financial, optimization, or simulation models. | Dynamic airline ticket pricing; factory shift scheduling. |
| **Data-Driven** | Querying and slicing massive historical datasets. | Data warehouse exploration and OLAP multi-dimensional analysis. |
| **Communication-Driven** | Group collaboration and shared decision workflows. | Virtual war-rooms, shared decision boards, collaborative tools. |
| **Document-Driven** | Retrieving and indexing unstructured text artifacts. | Legal contract search, policy compliance archives. |
| **Knowledge-Driven** | Domain expert rules or AI recommendation engines. | Real-time credit-card fraud scoring and medical triage alerts. |

## 3.2 Comparative Overview: TPS, MIS, DSS, EIS, and BI

| System Type | Primary Level | Decision Structure | Core Input & Processing | Primary Output |
| :--- | :--- | :--- | :--- | :--- |
| **TPS** | Operational | Structured | High-volume daily transactions (OLTP). | Updated master records, receipts, triggers. |
| **MIS** | Tactical | Structured / Routine | Summarized TPS data. | Scheduled periodic and exception reports. |
| **DSS** | Tactical / Strategic | Semi-structured | Data + quantitative models + user parameters. | Interactive *what-if*, sensitivity, and optimization outputs. |
| **EIS** | Strategic | Unstructured | Aggregated internal + external market data. | High-level executive scorecards and drill-down briefs. |
| **BI** | All Levels | Semi- to Unstructured | Data warehouse (OLAP) + mining + ML. | Interactive dashboards, forecasts, prescriptive alerts. |

---

# 4. Business Intelligence (BI) Architecture & Analytics Maturity

**Business Intelligence (BI)** is the overarching architectural umbrella—spanning tools like Power BI, Tableau, and Qlik—that transforms raw operational records into actionable insight, creating a **single version of the truth** across departments.

## 4.1 The Five-Stage BI Pipeline (OLTP vs. OLAP)

1. **Data Sources (OLTP):** ERP, CRM, POS terminals, web clickstreams, and external feeds.
2. **ETL Layer:** Extract, Transform, and Load pipelines that cleanse, deduplicate, and standardize heterogeneous records.
3. **Data Warehouse & Data Marts:** Subject-oriented, integrated, time-variant historical repositories.
4. **Analytics Engine (OLAP):** Multi-dimensional slicing/dicing, data mining, and machine learning inference.
5. **Visualisation Layer:** Self-service dashboards, automated KPI alerts, and executive scorecards.

| Architectural Dimension | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
| :--- | :--- | :--- |
| **Primary Purpose** | Run day-to-day business operations. | Analyze historical trends and business performance. |
| **Workload Pattern** | Many short, concurrent reads, inserts, and updates. | Complex, long-running read-only aggregations and joins. |
| **Data Structure** | Current, highly granular, normalized ($3\text{NF}$) tables. | Historical, summarized, denormalized star/snowflake schemas. |
| **Typical Users** | Frontline clerks, cashiers, customers, mobile apps. | Business analysts, middle managers, executives. |
| **Banking Example** | Recording a single ATM cash withdrawal in real time. | Comparing ATM withdrawals by branch, month, and segment. |

## 4.2 The Four-Stage Analytics Maturity Ladder

- **1. Descriptive (*"What happened?"*):** Historical KPI reporting, monthly sales summaries, and operational dashboards.
- **2. Diagnostic (*"Why did it happen?"*):** Interactive drill-downs, root-cause variance investigation, and anomaly isolation.
- **3. Predictive (*"What will happen?"*):** Statistical forecasting, customer churn propensity models, and credit default scoring.
- **4. Prescriptive (*"What should we do?"*):** Mathematical optimization and automated next-best-action recommendations.

---

# 5. Knowledge Management (KM) & the SECI Model

**Knowledge Management (KM)** is the systematic discipline of capturing, organizing, sharing, and applying an organization's intellectual assets to accelerate learning and sustain competitive advantage.

- **Four-Stage KM Lifecycle:** (1) Create/capture $\rightarrow$ (2) Store/organize $\rightarrow$ (3) Share/transfer $\rightarrow$ (4) Apply/reuse.
- **Tacit vs. Explicit Knowledge:** *Explicit* knowledge is codified in manuals, wikis, and databases; *Tacit* knowledge resides in human intuition, craft, and experience—making it uniquely difficult for competitors to imitate (linking directly to the Resource-Based View).

## 5.1 Nonaka & Takeuchi's SECI Conversion Spiral

| SECI Conversion Mode | Knowledge Transition | Core Mechanism & IS Support | Practical Example |
| :--- | :--- | :--- | :--- |
| **Socialisation** | $\text{Tacit} \rightarrow \text{Tacit}$ | Mentoring, job shadowing, live collaboration platforms (Teams, Slack). | A junior analyst shadowing a senior underwriter during loan reviews. |
| **Externalisation** | $\text{Tacit} \rightarrow \text{Explicit}$ | Articulating know-how into checklists, process models, or wikis. | A senior nurse documenting unwritten triage heuristics into a clinical protocol. |
| **Combination** | $\text{Explicit} \rightarrow \text{Explicit}$ | Merging, indexing, and synthesizing existing documents in DMS/BI tools. | Compiling quarterly branch audits and CRM logs into an executive risk brief. |
| **Internalisation** | $\text{Explicit} \rightarrow \text{Tacit}$ | Learning by doing through simulations, e-learning, and hands-on practice. | New staff mastering ERP order workflows using interactive training sandboxes. |

---

# 6. Case Analysis, Operational Challenges & Ethical Governance

## 6.1 Commercial Bank Lending Decisions Across Tiers

| Level | Lending Decision | Structure | Supporting IS | Automation Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **Operational** | Approve personal loan $<\text{LKR } 500,000$. | Structured | Rule-based credit scoring inside Loan Origination TPS. | Fully automatable when inputs are verified. |
| **Tactical** | Approve an SME working-capital facility. | Semi-structured | DSS combining cash-flow models, CRIB credit report, and officer judgment. | Should **not** be fully automated; requires contextual nuance on business viability. |
| **Strategic** | Launch a fully digital SME lending product. | Unstructured | BI portfolio analytics, market intelligence, and EIS. | Executive judgment aided by predictive scenario analysis. |

## 6.2 Operational Barriers & Ethical Imperatives

- **Four Decision-Support Pitfalls:** Poor source data quality, information overload (dashboard clutter without insight), weak managerial analytical literacy, and cultural resistance to evidence-based accountability.
- **Ethical & Regulatory Governance:** Automated credit or HR scoring models risk encoding historical discrimination (**algorithmic bias**). Under **Sri Lanka's PDPA No. 9 of 2022**, organizations must uphold **purpose limitation**, **transparency** (explainability of automated decisions), and **named human accountability** for every consequential decision.

---

# Lecture Notes
![[IS2208 ISMS 02 IS and Business Decision Making.pptx]]
