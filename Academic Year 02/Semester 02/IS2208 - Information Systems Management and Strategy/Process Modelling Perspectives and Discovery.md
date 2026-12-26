This topic note covers Business Process Modelling and Process Discovery (`ORGD.BPMG.1` and `ORGD.BPMG.3`), examining the four core process modelling perspectives (control-flow, functional, data, organisational) alongside value-added classification, mastering BPMN 2.0 notation and the Seven Process Modelling Guidelines (7PMG), evaluating evidence-, interview-, and workshop-based discovery techniques (including Process Mining), and verifying syntactic, semantic, and pragmatic model quality.

---

# 1. Process Modelling Scope & The Five Perspectives

**Process modelling** abstracts operational complexity into formal visual diagrams so business stakeholders and technical teams share an unambiguous blueprint—exposing bottlenecks before expensive software configuration begins.

- **Boundaries & Scope Rule:** Explicitly anchor every model by its start trigger and terminal outcome (e.g., *Application received $\rightarrow$ Loan disbursed*). Ambiguous scope (e.g., whether "issue transcript" begins at form submission or fee payment) produces inconsistent, unusable models.

## 1.1 The Four Core Perspectives (`ORGD.BPMG.1`) & Value Lens

| Modelling Perspective | Core Question Answered | Loan Application Example | BPMN 2.0 Representation |
| :--- | :--- | :--- | :--- |
| **Control-Flow** | **WHEN** (In what order? What conditions?) | Check docs $\rightarrow$ Assess credit $\rightarrow$ Approve or Reject. | Sequence flows, gateways, start/end events. |
| **Functional** | **WHAT** work is performed? | Check documents, assess credit, disburse funds. | Activities (atomic tasks & sub-processes). |
| **Data** | **WHICH** information is consumed or produced? | Application form, CRIB report, rejection/offer letter. | Data objects, data stores, message payloads. |
| **Organisational** | **WHO** bears responsibility for each task? | Customer, Loan Officer, Credit Analyst, Operations. | Pools (participants) and Swimlanes (roles). |

- **The Value-Added Lens (Feeding Lecture 10 Analysis):**
  - **Value-Adding (VA):** Directly delivers an outcome the customer willingly pays for (e.g., assessing credit eligibility, disbursing loan funds).
  - **Business Value-Adding (BVA):** Required by corporate risk controls or regulators rather than the customer (e.g., AML/KYC screening, audit logging).
  - **Non-Value-Adding (NVA):** Pure operational waste targeted for elimination by IS automation (e.g., re-keying paper forms across systems, waiting for physical signatures, rework loops).

---

# 2. BPMN 2.0 Notation & Modelling Quality Standards

Maintained by the Object Management Group (OMG) and standardized as **ISO/IEC 19510**, **Business Process Model and Notation (BPMN 2.0)** bridges intuitive readability for business managers with executable precision for workflow engines.

| Notation | Primary Purpose | Target Audience |
| :--- | :--- | :--- |
| **Flowchart** | Quick procedural sketches of simple steps. | General / any stakeholder. |
| **UML Activity Diagram** | Software class/system behavior modeling. | Software engineers & system analysts. |
| **EPC (Event-Driven Process Chain)** | Legacy ERP process documentation (classic SAP). | ERP functional consultants. |
| **Value Stream Map (VSM)** | Lean manufacturing flow, wait times, and waste analysis. | Operations & Lean improvement teams. |
| **BPMN 2.0** | End-to-end business processes from discovery to automation. | Shared bridge between **Business & IT**. |

![BPMN 2.0 Swimlane Example, Modelling Perspectives & Process Discovery](Images/bpmn_loan_example_and_discovery.png)

## 2.1 Core BPMN 2.0 Element Taxonomy

1. **Flow Objects (What Happens):**
   - *Events (Circles):* Thin border = **Start**; double border = **Intermediate** (e.g., timer, incoming message); thick border = **End**.
   - *Activities (Rounded Rectangles):* Atomic **Tasks** (labeled strictly as `Verb + Object`, e.g., *"Check documents"*) or collapsed **Sub-Processes (`+`)**.
   - *Gateways (Diamonds):* Control-flow routing splits and joins: **Exclusive XOR (`×`)** takes exactly one branch; **Parallel AND (`+`)** activates all branches concurrently; **Inclusive OR (`○`)** activates one or more branches.
2. **Connecting Objects (How Flow Moves):**
   - *Sequence Flow (Solid Arrow $\longrightarrow$):* Execution order **within a single pool** (never crosses pool boundaries).
   - *Message Flow (Dashed Arrow $\dashrightarrow$):* Communication **between separate pools/participants** (e.g., Customer $\dashrightarrow$ Bank).
   - *Association (Dotted Line):* Links data objects or text annotations to activities.
3. **Swimlanes (Who Executes):**
   - *Pool:* Represents an independent organization or major participant (a **"black-box" pool** hides internal workflow steps).
   - *Lane:* Subdivides a pool into internal departments or functional roles (e.g., Loan Officer, Credit Analyst, Operations).
4. **Artifacts:** Data objects (documents/records), data stores, groups, and explanatory text annotations.

## 2.2 Modelling Guidelines (7PMG) & Three Quality Dimensions

Adapted from Mendling, Reijers, and van der Aalst (7PMG, 2010):
- **Minimise Elements:** Decompose any model exceeding $\sim 50$ elements into sub-processes.
- **Single Start & Single End:** Prefer one start and one end event per process where semantically valid.
- **Block-Structured Gateways:** Pair every split gateway with a matching join gateway of the identical type (`XOR` with `XOR`, `AND` with `AND`).
- **Avoid Inclusive (`OR`) Gateways:** They introduce semantic ambiguity and reader confusion.
- **Verb–Object Labeling:** Label tasks cleanly (`Assess credit`, never `Credit assessing` or `Step 2`).

| Quality Dimension | Verification Question | Assurance Mechanism |
| :--- | :--- | :--- |
| **Syntactic Quality** | Does the diagram obey BPMN 2.0 structural rules (valid connectors, no deadlocks)? | **Verify** via modeling tool validator checks. |
| **Semantic Quality** | Does the model faithfully and completely reflect real-world operational behavior? | **Validate** against domain experts and live event logs. |
| **Pragmatic Quality** | Can the target business and IT audience read and interpret it effortlessly? | **Certify** usability, layout clarity, and naming consistency. |

---

# 3. Process Discovery & Technique Families (`ORGD.BPMG.3`)

**Process discovery** (BPM Lifecycle Phase 2) constructs an accurate **AS-IS process model** by reconciling fragmented knowledge between **domain experts** (who know what work happens, often thinking in specific anecdotes like *"what happened last Tuesday"*) and **process analysts** (who know how to abstract general BPMN flows).

## 3.1 Evidence-Based, Interview-Based, and Workshop-Based Techniques

| Technique Family | Specific Methods | Strengths | Limitations & Risks |
| :--- | :--- | :--- | :--- |
| **Evidence-Based** | **Document Analysis** (SOPs, forms, screens); **Observation** (passive shadowing or active mystery-customer); **Process Mining** (reconstructing flows from ERP/CRM/HIS event logs). | High **objectivity**; uncovers real workarounds; process mining exposes hidden wait times and every variant. | SOPs are often outdated; observation triggers the **Hawthorne effect** (staff act differently when watched); mining misses offline manual steps. |
| **Interview-Based** | Structured 1-on-1 interviews (**top-down** from process owner or **bottom-up** from frontline staff; forward from start or backward from outcome). | Captures **rich nuance**, edge-case exceptions, and *why* workarounds exist. | Time-consuming scheduling; **subjective bias** (staff describe ideal rules or only recent memorable cases); slow validation cycles. |
| **Workshop-Based** | Group modeling sessions uniting all roles with a **facilitator**, a **live modeller**, domain experts, and an empowered **process owner**. | **Immediate feedback**, resolves cross-department conflict in real time, builds strong **buy-in** for TO-BE change. | Logistically difficult to gather everyone simultaneously; **dominant voices** or hierarchy can silence junior frontline truths. |

## 3.2 Process Mining Mechanics & Event Log Minimum Schema

Process mining tools (Celonis, Disco, ProM, Microsoft Power Automate Process Mining) automatically execute **Discovery** (inferring the AS-IS graph), **Conformance Checking** (comparing reality against the intended BPMN), and **Enhancement** (overlaying queue times and bottlenecks) provided the source IS logs at least three mandatory attributes per event:

| `Case ID` | `Activity` | `Timestamp` | `Resource` *(Optional)* |
| :--- | :--- | :--- | :--- |
| `LN-1041` | Application received | `2026-03-02 09:14` | Branch |
| `LN-1041` | Check documents | `2026-03-02 11:40` | Officer A |
| `LN-1041` | Assess credit | `2026-03-05 15:02` | Analyst B |
| `LN-1042` | Application received | `2026-03-02 09:31` | Online |

> [!info] Quantitative Bottleneck Visibility
> Notice in the log above that `LN-1041` waited **over 3 days** between `Check documents` (`Mar 2 11:40`) and `Assess credit` (`Mar 5 15:02`)—invisible on an organization chart, yet immediately quantified by process mining.

---

# 4. Scenario-Based Discovery Selection & Hospital OPD Case

## 4.1 Decision Matrix: Choosing Discovery Techniques (`ORGD.BPMG.3`)

| Business Scenario | Recommended Discovery Strategy & Justification |
| :--- | :--- |
| **Highly automated IS with rich event logs** (e.g., online banking) | **Process Mining** first for objective variant & wait-time discovery, followed by targeted **interviews** to explain anomalies. |
| **Manual, paper-heavy counter workflow** (e.g., land registry) | **Observation** + **Document Analysis** of physical forms and registers (no digital event logs exist). |
| **Cross-departmental process with conflicting views** | **Workshops** with all roles and the process owner to resolve hand-off disputes in one room. |
| **Specialist, expert-driven work** (e.g., surgical scheduling) | **Bottom-up Interviews** + **Observation** to capture tacit judgment without pulling specialists into long workshops. |
| **Heavily regulated workflow** (e.g., bank KYC / AML) | **Document Analysis** of statutory rules first, validated via **Interviews** to verify actual compliance vs. shortcuts. |
| **Tight timeline & urgent stakeholder buy-in** | **1–2 focused Workshops** with live BPMN modeling and immediate sign-off. |

## 4.2 Case Walkthrough: Colombo Private Hospital Outpatient (OPD) Waits

*Scenario: Patients experience 3-hour OPD waits. The Hospital Information System (HIS) timestamps registration, consultation, and billing, while the pharmacy still uses paper prescriptions and doctors are difficult to schedule.*
- **Sequenced Discovery Plan:**
  1. **Process Mining (HIS Logs):** Extract `Patient Visit ID`, `Activity`, and `Timestamps` from registration through billing to quantify exact queue bottlenecks objectively without taking doctors' time.
  2. **Observation (Pharmacy & OPD Floor):** Shadow during both a peak morning rush and a quiet afternoon to capture paper-prescription handling and manual workarounds invisible to the HIS.
  3. **Bottom-Up Interviews:** Interview nurses, receptionists, and pharmacists (and brief targeted slots with senior clinicians) to understand exception paths and root causes.
  4. **Validation Workshop:** Run one concise cross-role workshop to reconcile conflicting hand-offs and certify the **AS-IS model** ahead of root-cause analysis (Lecture 10).

---

# Lecture Notes
![[IS2208 ISMS 06 Process Modelling Perspectives and Discovery.pptx]]
