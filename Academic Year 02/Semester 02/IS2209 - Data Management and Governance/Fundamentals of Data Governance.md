This topic note establishes the **fundamentals of enterprise Data Governance**—covering the **value and compliance imperative** behind governing data assets, the **three structural components** (Policies, Procedures, Roles), **governance levels and scalable program design**, **operating model topologies** (Centralized, Federated, Replicated), **role accountability** (CDO, DPO, Data Owners, Data Stewards, Data Custodians), and **implementation roadmaps aligned with Sri Lanka's Personal Data Protection Act (PDPA), No. 9 of 2022**.

---

# 1. Motivation, Value Creation & The Compliance Imperative

As established in [[Introduction to Data Governance and Management]], **Data Management** focuses on extracting technical and operational value across the 8-stage data lifecycle (Generation $\rightarrow$ Collection $\rightarrow$ Storage $\rightarrow$ Processing $\rightarrow$ Management $\rightarrow$ Analysis $\rightarrow$ Visualization/Interpretation $\rightarrow$ Destruction), whereas **Data Governance** focuses on *how decisions are made about data* and *how people and processes are expected to behave in relation to data*.

- **The Kitchen Cupboard Analogy:** An ungoverned data estate resembles a chaotic restaurant kitchen with cooks colliding over unlabeled ingredients and grease fires. A governed system mirrors a disciplined pantry where *"everything has a place and container, clear containers help items get used, square containers save space, and items must earn their real estate"*—maximizing accessibility while minimizing waste and risk.
- **Cost vs. Value Axiom:** Raw data sitting idle in servers is strictly an organizational **cost** (storage, security, liability); data generates **business value** only when it is trusted, discoverable, compliant, and actively used for decisions.
- **Financial Controller Analogy:** Just as **Auditors and Financial Controllers** set and enforce rules (compliance, accuracy, transparency, control) for managing *financial assets*, **Data Governance Professionals** establish policies (quality, security, access, lifecycle) for managing *data assets*.

## 1.1 Five Drivers & Four Core Guarantees
Organizations adopt formal Data Governance to eliminate five recurring operational failures and guarantee four baseline properties:
- **Single Source of Truth:** Eliminating conflicting KPIs and duplicate customer records across siloed CRM, billing, and ERP databases.
- **Better Decision Making:** Ensuring analytics, executive dashboards, and BI reports draw from verified, consistent datasets.
- **Operational Efficiency:** Reducing engineering rework caused by unclear ownership, broken schemas, and manual data reconciliation.
- **Regulatory Compliance:** Satisfying binding privacy statutes (GDPR, HIPAA, CCPA, EU AI Act 2024, and Sri Lanka's PDPA No. 9 of 2022).
- **AI & Innovation Readiness:** Supplying clean, lineage-tracked, bias-audited datasets required for machine learning and enterprise AI.

> [!important] What Data Governance Ensures (The 4 Guarantees)
> Every effective Data Governance program continuously guarantees: **(1) Data Quality** (accuracy, completeness, consistency), **(2) Data Availability** (authorized timely access), **(3) Data Security & Privacy** (protection against breaches and unauthorized disclosure), and **(4) Data Compliance** (adherence to statutory laws, industry regulations, and internal policies).

## 1.2 Data Compliance Hierarchy & Real-World Enforcement Penalties
**Data Compliance** is the formal governance structure ensuring an organization's data collection, storage, processing, and sharing obey applicable **Laws $\rightarrow$ Requirements $\rightarrow$ Rules $\rightarrow$ Governance $\rightarrow$ Regulations $\rightarrow$ Policies**. Because enterprises accumulate vast volumes of **Personally Identifiable Information (PII)**, failing to govern sensitive data triggers severe statutory penalties and reputational collapse:

| Organization | Regulator / Statute | Core Governance Failure | Penalty Imposed |
| :--- | :--- | :--- | :--- |
| **Facebook / Meta** | US FTC (2019) | Misrepresenting user privacy controls & third-party data exposure | **$\$5.0\text{ Billion}$** + mandatory privacy board & FTC monitoring |
| **Equifax** | CFPB & US States (2019) | Unpatched vulnerability exposing SSNs & credit cards of $150\text{M}$ people | **$\$700\text{ Million}$** total settlement ($\$275\text{M}$ direct enforcement action) |
| **British Airways** | UK ICO / GDPR (2019) | Weak web application security exposing passenger booking & payment data | **$£183\text{M}$ / $\$230\text{M}$** proposed ($\sim 1.5\%$ of annual revenue) |
| **Google** | CNIL France / GDPR (2019) | Lack of transparency & valid consent for ad personalization | **$\$57\text{ Million}$** ($\text{€}50\text{M}$) |
| **Meta, Amazon, TikTok, LinkedIn, Uber, WhatsApp** | EU GDPR Enforcement (as of Mar 2025) | Cross-border transfers, unlawful ad targeting, consent & transparency breaches | **Top GDPR Fines:** Meta ($\text{€}1.2\text{B}$, $\text{€}405\text{M}$, $\text{€}390\text{M}$, $\text{€}251\text{M}$), Amazon ($\text{€}746\text{M}$), TikTok ($\text{€}345\text{M}$), LinkedIn ($\text{€}310\text{M}$), Uber ($\text{€}290\text{M}$), WhatsApp ($\text{€}225\text{M}$), Google ($\text{€}150\text{M}$) |

---

# 2. Core Components, Program Scope & Scalable Governance Architecture

Per the **DAMA-DMBOK (2nd Edition, Chapter 3)**, **Data Governance (DG)** is *"the exercise of authority and control (planning, monitoring, and enforcement) over the management of data assets."* It combines people, processes, and technologies to keep corporate data understandable, correct, complete, trustworthy, secure, and discoverable.

![[dg_components_and_levels.png]]

## 2.1 The Three Main Components: Policies, Procedures & Roles
1. **Policies (*WHAT* are the rules for managing data?):**
   - **Data Access Policy:** Rules governing who may request, view, or modify specific datasets.
   - **Data Security Policy:** Technical and organizational rules protecting assets from breaches and unauthorized exfiltration.
   - **Data Privacy Policy:** Rules governing lawful collection, consent, and processing of personal data (e.g., HIPAA for US patient medical records, PDPA in Sri Lanka).
   - **Data Retention Policy:** Rules defining active storage durations, archival tiers, and certified secure disposal.
   - **Data Quality Policy:** Rules enforcing accuracy, completeness, uniqueness, and reliability thresholds.
2. **Procedures (*HOW* do we implement the defined policies?):**
   - *Worked Anonymization Example (HIPAA Analytics):* Before releasing clinical records (`Patient ID`, `Name`, `Date of Birth`, `Address`, `Diagnosis`) to analysts, a governance procedure transforms the table by **(a) removing direct identifiers** (`Name`), **(b) assigning pseudonymized codes** (`Patient ID 001` $\rightarrow$ `Patient Code A101`), and **(c) generalizing indirect identifiers** (`1985-04-23` $\rightarrow$ `Age Group 30-40`; `123 Main St, Townsville` $\rightarrow$ `Region 1`).
3. **Roles (*WHO* is accountable and responsible?):**
   - **Data Owner (*Accountable*):** Domain leader who approves and *defines* policy for a dataset.
   - **Data Steward (*Responsible*):** Operational specialist who *implements* policy, maintains quality, and curates metadata.

## 2.2 Eight Program Focus Areas & Three Decision Levels
An enterprise Data Governance program typically spans **eight scope areas**:
1. **Strategy:** Defining and communicating Data Strategy and Data Governance Strategy.
2. **Policy:** Setting/enforcing policies for metadata, access, usage, security, and quality.
3. **Standards & Quality:** Enforcing Data Quality and Data Architecture standards.
4. **Oversight:** Hands-on observation, audit, and remediation (data stewardship).
5. **Compliance:** Meeting statutory and contractual data obligations.
6. **Issue Management:** Identifying, escalating, and resolving data security, quality, ownership, or terminology disputes.
7. **Data Management Projects:** Sponsoring initiatives that upgrade engineering and governance maturity.
8. **Data Asset Valuation:** Defining standardized methods to quantify the business value of data assets.

These activities operate across **three vertical governance levels** linked by bidirectional **Communication** and **Decision & Escalation Paths**:
- **Strategic Level:** Executive steering (CDO, Data Governance Council) setting enterprise-wide policy and investment priorities.
- **Tactical Level:** Cross-functional coordination (Data Governance Board, Data Owners) translating strategy into domain standards and resolving inter-departmental conflicts.
- **Operational Level:** Day-to-day execution (Data Stewards, Data Custodians) enforcing quality rules, lineage, access tickets, and metadata curation.

## 2.3 Building a Scalable & Continuous Governance Program
Data governance is **not a "one-and-done" project**—it must be **Sustainable, Embedded, and Measured**. Organizations scale governance via a **5-Step Framework** reinforced by the **Alation Active Data Management Methodology** continuous loop:

| Step | Action | Core Engineering & Governance Deliverables |
| :---: | :--- | :--- |
| **1** | **Perform Due Diligence** | Audit who holds access to data, map cross-system/external flows, and evaluate vendor compliance. |
| **2** | **Build a Data Inventory** | Discover all personal/sensitive data repositories, physical storage locations, and current access rights. |
| **3** | **Build Controls** | Formalize internal/external policies, enforce **least-privilege** access on vendors/staff, and run periodic audits. |
| **4** | **Form a Data Governance Panel** | Convene Legal, IT, Marketing, and business representatives to adjudicate access requests and business impact. |
| **5** | **Provide Accurate & Clear Notice** | Publish transparent notices (opt-in/opt-out), train employees, and notify vendors of governance updates. |

- **Continuous Improvement Loop (Alation):** *Establish Governance Framework* (vision & people) $\rightarrow$ *Populate Data Catalog* (technical/business metadata & lineage) $\rightarrow$ *Empower Data Stewards* (workflows & peer review) $\rightarrow$ *Curate Assets* (trust flags, glossaries, quality metrics) $\rightarrow$ *Apply Policies & Controls* $\rightarrow$ *Drive Community Collaboration* $\rightarrow$ *Monitor & Measure* (policy conformance & audit reports).

---

# 3. Operating Models & Organizational Role Taxonomy

DAMA-DMBOK separates the enterprise governance org chart into two complementary halves: the **Legislative & Judicial View ("Do the right things")** led by the **Chief Data Officer (CDO)** (Steering Committee, Data Governance Council, Data Governance Office, Data Owners, Chief/Executive/Coordinating/Business Data Stewards), and the **Executive View ("Do things right")** led by the **Chief Information Officer (CIO)** (IT Organizations, Data Management Services, Data Architects, Technical Data Stewards, PMO/Projects).

![[dg_operating_models_and_roles.png]]

## 3.1 Three Governance Operating Model Types

| Operating Model | Structural Topology | Best-Fit Enterprise Context | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Centralized** | **One** central Data Governance organization oversees all activities across all regions and subject areas. | Smaller or tightly integrated enterprises needing strict uniformity. | High consistency, but risks bottlenecks and slow response to local BU needs. |
| **Federated** | **One** central DG organization coordinates shared standards/definitions across multiple autonomous **Business Units**. | Multi-division enterprises balancing global interoperability with local agility. | Strong balance of standardization and autonomy; requires mature coordination. |
| **Replicated** | **Each Business Unit** adopts its own independent instance of the same DG operating model and standards. | Highly decentralized conglomerates or regionally regulated subsidiaries. | Fast local execution, but harder to enforce cross-BU master data consistency. |

## 3.2 Core Organizational Roles & Responsibilities
- **Board of Directors & Executive Sponsor:** Provides top-level strategic oversight, funding, and executive mandate.
- **Data Governance Council (Steering Committee — *Strategic*):** Senior cross-departmental body guiding strategy, approving enterprise policies, and resolving cross-domain conflicts.
- **Data Governance Board (*Tactical*):** Focuses on tactical implementation decisions; the Data Administrator interacts with this board for day-to-day operations.
- **Chief Data Officer (CDO):** Senior executive leading the DG program—develops strategy/policies, coordinates owners and stewards, champions data-driven decisions, and monitors program effectiveness.
- **Data Protection Officer (DPO):** Oversees statutory privacy compliance (e.g., PDPA / GDPR), breach notifications, and data subject rights.
- **Data Owner:** Accountable for a specific data domain (e.g., Patient Records); sets business rules, classification, and access approvals.
- **Data Steward:** Acts as the **bridge between Business and IT**—enables access to quality data, maintains the **Business Glossary** (system of record for business terms), and monitors data quality.
- **Data Custodian:** Technical specialist managing **data in transit and at storage points**—backups, encryption, network security, and access enforcement.
- **Data User:** Any employee using accessible data to create business value (marketers, researchers, doctors, executives). *Not a formal DG governance authority*, yet essential to consult when designing usable policies.

## 3.3 Worked Case Study: ABC Hospital Role Mapping

| Role | Hospital Accountability | Concrete Operational Tasks |
| :--- | :--- | :--- |
| **Chief Data Officer** | Oversees hospital-wide DG program & resolves conflicts | Approves policies for EHR, lab, and billing data; arbitrates Radiology vs. Cardiology sharing disputes; ensures HIPAA/local compliance; reports metrics to management. |
| **Data Steward** | Ensures clinical data quality & controlled accessibility | Verifies patient admission completeness before doctor/nurse use; works with IT on EHR lab delivery; standardizes medical codes; deduplicates patient records. |
| **Data Custodian** | Manages storage, movement & technical security | Runs encrypted backups on hospital/cloud servers; secures lab-to-portal transfers; enforces encryption and role-based access to medical devices and DBs. |
| **Data User** | Consumes data to deliver care & insights | **Doctors** review history/labs for treatment; **Nurses** update charts & medication logs; **Administrators** track bed occupancy; **Researchers** analyze anonymized cohorts. |

---

# 4. Implementing Governance, Tooling & Sri Lanka PDPA Alignment

## 4.1 Readiness Assessment & BARC Implementation Best Practices
Before launching a DG program, assess four readiness pillars: **(1) Data Management Maturity** (current capabilities and business perception), **(2) Capacity to Change**, **(3) Collaborative Readiness**, and **(4) Business Alignment**. Follow proven implementation guidelines (BARC):
- **Never Launch Without Executive Support:** Cultural change is mandatory; governance fails if treated purely as an IT policing exercise.
- **Avoid "Big Bang" Rollouts:** Treat DG as an iterative stream of **small pilot sub-projects (each $\le 3$ months)** targeting high-value or high-risk data (e.g., patient records), then expand incrementally.
- **Win Acceptance Through Transparency:** Involve stakeholders early with no hidden agendas; governance **must not feel like a burden**—employees must understand its value.
- **Do Not Reinvent the Wheel:** Reuse established frameworks (**COBIT, DAMA-DMBOK, ISO 8000, ISO 27001**), templates, and tools; appoint a program manager with strong political and communication skills.

## 4.2 Open-Source & Enterprise Governance Tooling Stack
Data governance is achieved by **combining specialized tools**, never relying on a single monolithic product:

| Capability Layer | Open-Source Ecosystem | Enterprise / Standards Ecosystem |
| :--- | :--- | :--- |
| **Metadata & Data Catalog** | **Apache Atlas**, **OpenMetadata**, **DataHub** | Collibra, Alation |
| **Security & Access Policies** | **Apache Ranger** | Cloud IAM, RBAC/ABAC policy engines |
| **Data Quality & Validation** | **Great Expectations** | Talend, Informatica, IBM MDM (Quality & MDM) |
| **Operational Pipelines** | **Apache Airflow**, **dbt** | ETL pipelines, Healthcare standards (**HL7, FHIR, DICOM**) |
| **Governance & Compliance** | Policy-as-code workflows | **COBIT**, **DAMA-DMBOK**, **ISO 8000**, **ISO 27001**, **HIPAA** tools |

## 4.3 Aligning with Sri Lanka's PDPA (No. 9 of 2022) & Bank Case Study
In Sri Lanka, the **Data Protection Authority (DPA)** enforces the **Personal Data Protection Act (PDPA), No. 9 of 2022**. Many local enterprises already operate *informal rules* (ad-hoc spreadsheets, verbal approvals); an effective DG engagement translates those informal habits into **formal methods and controls** by answering three foundational questions:
1. *Where does all personal data exist across the organization?*
2. *How is data ownership assigned within the organization?*
3. *Should ownership of each dataset be single-point or collaborative?*

> [!tip] Worked Case Study: Customer Data Governance Policy for a Sri Lankan Bank
> - **Scope of Personal Data:** Customer PII (names, NIC numbers, addresses, phone numbers), Employee HR/salary files, Loan applicant income records, and Online banking credentials/transactions.
> - **Problem Identified:** Customer records are duplicated and inconsistent across the **Loan Management System**, **Credit Card System**, and **CRM**.
> - **Proposed Governance Controls:** (1) Establish a **unique Customer Master ID**, (2) designate a **Data Owner** for customer master data, (3) enforce **standardized data formats** (e.g., NIC/phone regex validation), (4) implement **validation & deduplication** pipelines, (5) enforce **RBAC least-privilege access**, (6) document the **lawful purpose and basis** for processing under PDPA, and (7) establish **retention schedules and secure disposal**.
> - **Expected Outcome:** Single accurate view of every customer, higher data quality, and verifiable PDPA compliance.

---

# Lecture Notes
![[IS2209 - Lecture 05.pdf]]
