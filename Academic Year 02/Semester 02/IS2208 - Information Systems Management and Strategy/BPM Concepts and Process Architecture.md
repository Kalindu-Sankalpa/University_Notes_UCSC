This topic note covers Business Process Management (BPM) fundamentals and organisational process architecture (`ORGD.BPMG.1` and `ORGD.BPMG.4`), defining the six core characteristics of a business process, mapping the six-phase BPM lifecycle, classifying Management, Core, and Support processes, modeling Sequence, Decomposition, and Specialization relationships across Levels 1–4, and designing a Level 1 Process Landscape.

---

# 1. Business Process Fundamentals & Characteristics

A **business process** is a structured, repeatable, and measurable collection of coordinated events, activities, and decisions that transform inputs into valuable outputs for an internal or external customer.

- **Functional View vs. Process View:** Functional silos optimize vertical departments (sales, warehouse, finance) in isolation, leaving horizontal **hand-offs** invisible and unmanaged—causing queues, rework, and customer frustration across counters. A **process view** organizes work horizontally around end-to-end customer outcomes.
- **Naming Convention Invariant:** Every end-to-end process is named from its **start event to its end outcome** (e.g., *Order-to-Cash*, *Procure-to-Pay*, *Hire-to-Retire*, *Issue-to-Resolution*, *Record-to-Report*).

## 1.1 The Six Core Characteristics of a Business Process (`ORGD.BPMG.1`)

| Characteristic | Definition | Loan Application Running Example |
| :--- | :--- | :--- |
| **Events** | Atomic triggers or occurrences that happen instantaneously. | Loan application received; credit-check SLA deadline passed. |
| **Activities / Tasks** | Units of work performed by humans or software systems. | Verify KYC documents; assess credit history (CRIB). |
| **Decision Points** | Branching moments where execution splits across alternative paths. | Approve loan vs. reject application based on risk threshold. |
| **Outcomes** | Terminal end states delivering positive or negative closure. | Funds disbursed to customer (positive) or application declined (negative). |
| **Actors & Resources** | Human roles, organizational units, and IT systems executing tasks. | Loan officer, credit analyst, core banking & CRIB systems. |
| **Customer Value** | Tangible utility gained by the beneficiary upon completion. | Timely access to working-capital or personal funds. |

---

# 2. Business Process Management (BPM) & The Six-Phase Lifecycle

**Business Process Management (BPM)** is both a managerial discipline and a suite of analytical methods and technologies designed to analyze, design, execute, monitor, and continuously improve organizational processes.

- **Strategic Drivers:** Eliminating bottlenecks and waste (**Efficiency**), minimizing defects and variance (**Quality**), and enabling rapid operational adaptation when corporate strategy shifts (**Agility**).
- **Managerial Ownership:** Enterprise systems enforce and automate workflows, whereas BPM provides the managerial governance—assigning explicit process goals, performance KPIs, and cross-functional accountability.

![BPM Lifecycle and Organisational Process Architecture](Images/bpm_lifecycle_and_architecture.png)

## 2.1 The Six-Phase BPM Lifecycle (Dumas et al.)

1. **Process Identification (Lecture 5):** Defines the organization's overall process portfolio and constructs the **Process Architecture**, prioritizing which processes warrant redesign.
2. **Process Discovery (Lecture 6):** Captures empirical understanding of current execution and documents the **AS-IS process model**.
3. **Process Analysis (Lecture 10):** Identifies bottlenecks, waste, rework loops, and root causes using qualitative and quantitative techniques (e.g., Pareto analysis, cycle-time analysis).
4. **Process Redesign (Lecture 10):** Eliminates non-value-adding steps and innovates an improved **TO-BE process model**.
5. **Process Implementation (Lecture 8):** Deploys organizational change management alongside workflow automation (BPMS, RPA, enterprise integration).
6. **Process Monitoring & Controlling (Lecture 8):** Tracks live process KPIs (cycle time, defect rate, SLA adherence) to trigger continuous improvement cycles.

---

# 3. Process Classification & Architecture Design (`ORGD.BPMG.4`)

A **Process Architecture** is a macro-level blueprint depicting all processes across an enterprise and how they interrelate. While a **process model** acts like the architectural floor plan of a single building, the **process architecture** serves as the master map of the entire city.

| Architectural Dimension | Process Architecture | Process Model |
| :--- | :--- | :--- |
| **Scope & Granularity** | Macro-level map of **all** organizational processes and boundaries. | Micro-level execution logic of **one** specific process. |
| **Core Elements** | Process categories, landscapes, ownership, and inter-process links. | Events, activities, gateways, swimlanes, data objects (BPMN). |
| **Primary Audience** | Executives, steering committees, BPM Center of Excellence (CoE). | Process owners, business analysts, software developers. |
| **Rate of Change** | Evolves slowly alongside corporate strategy and business models. | Updated frequently during continuous improvement sprints. |

## 3.1 Classifying Processes: Management, Core, and Support

| Process Category | Strategic Purpose | Primary Customer | Impact of Failure | Representative Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Management Processes** | Plan, govern, steer, and monitor organizational compliance. | Board, executives, shareholders, regulators. | Strategic drift, regulatory sanctions. | Strategic planning, budgeting, risk & compliance, quality audits. |
| **Core Processes** | Create and deliver the value customers directly pay for (Value Chain). | **External paying customer.** | **Immediate:** revenue loss and customer churn. | *Hospital:* Access care, diagnose, treat, discharge.<br>*Bank:* Loan origination & interest servicing. |
| **Support Processes** | Provide infrastructure, talent, and internal services enabling core flows. | **Internal staff & core processes.** | Indirect operational degradation over time. | HR & rostering, IT support, procurement, facilities, hospital billing. |

> [!warning] Context-Dependent Classification Litmus Test
> Ask: *"If this process stopped tomorrow, would the external customer directly notice it in the core value they came to buy?"*
> - In a **hospital**, **Billing** is a **Support** process (patients visit to be treated, not billed).
> - In a **commercial bank**, **Loan Interest Billing** is a **Core** process (managing financial instruments is the core product customers transact for).

## 3.2 Three Inter-Process Relationships & Four Decomposition Levels

- **1. Sequence (Horizontal Hand-off):** The output of one process triggers the next along the value chain (e.g., `Receive Order` $\rightarrow$ `Fulfil Order` $\rightarrow$ `Invoice & Collect`).
- **2. Decomposition (Vertical Zoom-In):** Breaking a coarse process group into finer sub-processes across four standard levels:
  - *Level 1 (Process Landscape):* One-page executive view of Management, Core, and Support areas.
  - *Level 2 (Process Groups):* Functional groupings (e.g., *Treat Patient* $\rightarrow$ Diagnose, Operate, Care).
  - *Level 3 (End-to-End Processes):* Named start-to-end flows with a single accountable Process Owner (e.g., Pre-op $\rightarrow$ Surgery $\rightarrow$ Recovery).
  - *Level 4 (Process Models):* Detailed BPMN diagrams specifying tasks, gateways, and roles. *(Rule of thumb: stop decomposing when the next level describes single atomic tasks rather than process flows).*
- **3. Specialization (*"Is a kind of"*):** Variants of a generalized process tailored to specific channels or case types (e.g., `Open Account` specialized into *Savings*, *Current*, and *Minor's Account*).

## 3.3 Six-Step Case/Function Architecture Method & Hospital Case

Adapted from Dumas et al., architects systematically derive a Level 1 landscape by:
1. Identifying **Case Types** (customer segments, products, delivery channels).
2. Listing **Functions** (value-chain activities performed).
3. Building a **Case Type $\times$ Function Matrix** to spot shared vs. specialized flows.
4. **Grouping** cohesive cells into end-to-end processes.
5. **Classifying** each process as Management, Core, or Support.
6. **Drawing** the Level 1 Landscape and decomposing downward—verifying every process has **one Process Owner**, a **clear start/end event**, and a **defined customer**.

*Colombo Private Hospital Landscape Example:* **Management** (Strategy & planning, Clinical governance, Finance & budgeting, Quality & accreditation) $\rightarrow$ **Core Patient Value Chain** (`Access Care [Channelling/OPD]` $\rightarrow$ `Diagnose [Consult/Lab/Imaging]` $\rightarrow$ `Treat [Ward/Theatre/Pharmacy]` $\rightarrow$ `Discharge` $\rightarrow$ `Follow Up`) $\rightarrow$ **Support** (HR & rostering, Procurement & stores, Billing & insurance, IT & HIS, Facilities & biomedical).

---

# 4. Process Portfolios, Governance & Exam Design Practice

## 4.1 Portfolio Prioritisation Matrix & Governance Roles

| Strategic Importance | Poor Process Health | Good Process Health |
| :--- | :--- | :--- |
| **High Importance** | **Redesign First:** Urgent priority (e.g., slow SME loan approval blocking bank growth). | **Protect & Monitor:** Maintain KPIs; avoid unnecessary disruption. |
| **Low Importance** | **Quick Fixes / Standardise / Outsource:** Automate or buy commodity SaaS. | **Leave Alone:** Minimal management intervention required. |

- **Governance Roles:** The **Process Owner** holds end-to-end accountability for KPIs and improvements (preventing the *"owned by everyone, owned by no one"* trap); **Process Participants** execute tasks and supply frontline insight; **Process Analysts** discover and model workflows; and the **BPM Centre of Excellence (CoE)** maintains modeling standards and the enterprise architecture.

## 4.2 Exam Exercise Blueprint: Sri Lankan Mobile Operator

*Scenario: Telecom operator offering Prepaid, Postpaid, Home Broadband, and Mobile Wallet via dealer/online SIM sales, app/retail reloads, and a complaint call center.*
- **Case Types:** Prepaid Mobile, Postpaid Mobile, Home Broadband, Mobile Wallet.
- **Level 1 Classification:**
  - *Management:* Corporate Strategy, TRCSL Regulatory Compliance, Enterprise Risk Management.
  - *Core Value Chain:* `Acquire Customer (New Connection)` $\rightarrow$ `Deliver Network Service` $\rightarrow$ `Recharge & Bill` $\rightarrow$ `Support Customer (Complaint-to-Resolution)`.
  - *Support:* HR, Network Infrastructure Maintenance, IT Operations, Finance & Accounting.
- **Three Relationships Illustrated:** *Sequence* (`Acquire Customer` $\rightarrow$ `Deliver Service` $\rightarrow$ `Recharge & Bill`); *Decomposition* (`Recharge & Bill` $\rightarrow$ Meter Usage, Calculate Charges, Collect Payment); *Specialization* (`Recharge & Bill` specialized into *Prepaid Reload* vs. *Postpaid Monthly Billing*).

---

# Lecture Notes
![[IS2208 ISMS 05 BPM Concepts and Process Architecture.pptx]]
