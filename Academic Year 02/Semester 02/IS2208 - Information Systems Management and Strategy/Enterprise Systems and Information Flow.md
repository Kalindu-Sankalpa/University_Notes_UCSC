This topic note covers enterprise systems and organizational information flow (ACM/IEEE competency `FOUN.FOIS.6` and `LO 2` / `LO 3`), contrasting functional silos with end-to-end process orientation, decomposing the six architectural components of an enterprise system, evaluating ERP, CRM, SCM, and BI across Porter's Value Chain, and selecting appropriate information transmission methods including APIs, EDI, Web 2.0/3.0, IoT, and crowdsourcing.

---

# 1. Overcoming Functional Silos Through Process Integration

Traditional organizations evolve around vertical functional departments—sales, warehousing, manufacturing, finance, and HR—each running isolated software and private spreadsheets.

- **Failure Mode of Functional Silos:** Customer orders are re-keyed multiple times across departments, causing duplicated master data, conflicting inventory counts, slow manual hand-offs, and zero end-to-end visibility.
- **Process Orientation:** **Enterprise Systems (ES)** shift the organization from departmental optimization to **end-to-end process optimization** (e.g., *Order-to-Cash*, *Procure-to-Pay*, *Hire-to-Retire*).
- **Single Source of Truth:** Data is entered once at the point of origin into a **centralized shared database** and immediately propagated across all functional modules in real time.

![Enterprise Systems Architecture, Value Chain Integration & Transmission Channels](Images/enterprise_systems_architecture.png)

## 1.1 Anatomy of an Order-to-Cash (O2C) Flow

1. **Sales:** Creates a validated customer order against live pricing and credit limits.
2. **Warehouse:** Receives immediate pick/pack instructions and decrements available stock.
3. **Logistics:** Dispatches shipment and records digital Proof of Delivery (POD).
4. **Finance:** Automatically generates the invoice and posts receivables to the General Ledger upon shipment—sharing one unified customer, product, and invoice record.

## 1.2 Six Architectural Components of an Enterprise System

| Layer / Component | Functional Responsibility | Production Examples |
| :--- | :--- | :--- |
| **1. Presentation Layer** | Web, mobile, and desktop user interfaces; role-based portals and executive dashboards. | SAP Fiori launchpad, Salesforce Lightning UI. |
| **2. Application Modules** | Domain-specific business logic covering finance, HR, sales, procurement, inventory, and manufacturing. | General Ledger, MRP, Payroll, Order Management. |
| **3. Process / Workflow Engine** | Orchestrates configured business rules, multi-step approvals, and exception routing. | Purchase-order approval thresholds, leave routing. |
| **4. Integration Layer** | Connects the ES to external partners and legacy systems via APIs, middleware/ESB, and EDI. | REST/SOAP API gateways, MuleSoft, B2B EDI translators. |
| **5. Central Database** | Stores unified master data (customers, SKUs) and transactional records as the single source of truth. | Relational enterprise DBMS (HANA, Oracle, PostgreSQL). |
| **6. Infrastructure Layer** | Underlying compute, storage, virtualization, and networking—deployed on-premise, hosted, or SaaS. | AWS/Azure cloud clusters, enterprise WANs. |

---

# 2. Core Enterprise System Types Across the Value Chain

## 2.1 Enterprise Resource Planning (ERP)

**ERP** (e.g., SAP S/4HANA, Oracle Fusion, Microsoft Dynamics 365, Odoo) integrates internal back-office operations—Finance & Accounting, HR, Operations/Manufacturing, and Sales & Procurement—onto a unified platform.

| ERP Deployment & Strategy Trade-Off | Advantages | Risks & Constraints |
| :--- | :--- | :--- |
| **On-Premise Deployment** | Complete infrastructure control; supports deep bespoke code customisation. | High upfront CapEx; organization bears security patching and upgrade complexity. |
| **Cloud / SaaS Deployment** | Subscription OpEx; rapid deployment; automatic vendor security & feature updates. | Limited deep customisation; data residency compliance (e.g., PDPA) and vendor lock-in. |
| **Adopt Standard ("Vanilla")** | Embeds proven industry best practices; lower cost, faster go-live, painless upgrades. | Organization must re-engineer legacy habits; risk of losing a unique process differentiator. |
| **Customise Software** | Preserves existing internal workflows with minimal immediate staff disruption. | Escalates implementation cost, lengthens timelines, and locks in inefficient legacy habits. |

> [!tip] Golden Rule of ERP Standardisation
> **Standardise commodity support processes** (general ledger, payroll, expense claims) to capture vendor best practices and cut upgrade pain; **differentiate or customise only where a process creates genuine competitive advantage**.

- **Five Critical Success Factors (CSFs) for ERP Implementation:** (1) Active top-management sponsorship, (2) Clear, measurable business objectives, (3) Structured change management, (4) Early user involvement and training, and (5) Disciplined project & scope management.

## 2.2 Customer Relationship Management (CRM)

**CRM** (e.g., Salesforce, HubSpot, Zoho CRM, Dynamics 365) manages the downstream customer lifecycle—acquiring, retaining, and serving clients across marketing, sales, and service via a **360-degree customer view**.

- **Operational CRM (OLTP):** Automates customer-facing workflows—lead scoring, campaign execution, sales pipelines, and service ticketing.
- **Analytical CRM (OLAP):** Mines historical customer interactions to compute lifetime value (LTV), churn probability, and micro-segmentation.
- **Collaborative CRM:** Synchronizes shared customer records across branches, call centers, email, and partner portals so every touchpoint sees one conversation history.

## 2.3 Supply Chain Management (SCM) & Business Intelligence (BI)

- **Supply Chain Management (SCM):** Coordinates upstream and downstream flows across suppliers $\rightarrow$ manufacturers $\rightarrow$ distributors $\rightarrow$ retailers $\rightarrow$ customers:
  - *Materials Flow:* Moves downstream toward the end consumer.
  - *Information Flow:* Orders, demand forecasts, inventory levels, and shipment statuses move **bidirectionally**.
  - *Financial Flow:* Payments move upstream while credit terms and rebates flow both ways.
  - *Strategic Outcomes:* Reduces bullwhip uncertainty, minimizes stock-outs, lowers safety-stock holding costs, and accelerates fulfillment.
- **Business Intelligence (BI) Integration:** While transactional ES (**OLTP**) capture what happened, BI (**OLAP**) aggregates ERP, CRM, and SCM data into executive insight (e.g., Power BI, Tableau) without degrading frontline transaction latency.

---

# 3. Methods for Transmitting Organizational Information

Aligned with competency `FOUN.FOIS.6` and module `LO 3`, modern enterprises select communication channels and integration architectures to match business latency, security, and partner requirements.

## 3.1 Communication Networks & System-to-System Exchange

- **Network Scopes:** **LAN** (single facility/campus), **WAN / MPLS / SD-WAN** (multi-branch enterprise connectivity), **Internet & VPN** (encrypted tunnels over public infrastructure), **Wireless/4G/5G** (mobile workforce access), and **Cloud** (on-demand SaaS/IaaS delivery).

| Integration / Exchange Method | Technical Mechanism | Typical Enterprise Use Case |
| :--- | :--- | :--- |
| **EDI (Electronic Data Interchange)** | Standardized, machine-readable structured B2B documents. | Global apparel/retail purchase orders and advance shipping notices (ASNs). |
| **APIs & Web Services** | Real-time programmatic request/response (REST, SOAP, GraphQL). | Mobile banking app $\leftrightarrow$ core banking; real-time payment gateway authorization. |
| **Middleware / ESB** | Central integration bus routing, queuing, and transforming payloads. | Orchestrating legacy mainframes alongside modern cloud ERP and CRM. |
| **Managed File Transfer (SFTP)** | Encrypted, scheduled batch file transmission. | Nightly bank settlement files, bulk payroll disbursements. |

## 3.2 Web 2.0, Web 3.0, IoT & Crowdsourcing

- **Web 2.0 ("Enterprise 2.0"):** Participatory read-write tools—internal wikis, enterprise social networks, shared workspaces, and customer review communities—accelerating collaboration and Knowledge Management.
- **Web 3.0 & Decentralisation:** Encompasses the **Semantic Web** (machine-readable linked data and knowledge graphs) and **Blockchain / Smart Contracts** (tamper-resistant shared ledgers for untrusted multi-party provenance or trade finance).
  > [!warning] The Blockchain Architectural Sanity Check
  > Many Web 3.0 pilots stall before enterprise scale. Before proposing blockchain, always apply the acid test: *What consensus or trust problem does this solve that a conventional, permissioned relational database paired with authenticated APIs cannot solve faster and cheaper?*
- **Internet of Things (IoT):** Five-stage cyber-physical loop (**Sense $\rightarrow$ Connect $\rightarrow$ Store $\rightarrow$ Analyse $\rightarrow$ Act**) using sensors, LoRa/5G, and cloud ML for predictive maintenance, cold-chain logistics, and real-time shop-floor telemetry. *(Note: Every connected endpoint expands the cyber attack surface—addressed in security governance).*
- **Crowdsourcing:** Tapping large external networks for **ideas & innovation** (hackathons, open challenges), **micro-tasks** (data labeling, testing), **crowd intelligence** (traffic/mapping telemetry), and **crowdfunding**—requiring explicit management of quality control, IP ownership, privacy, and fair contributor compensation.

---

# 4. Applied Industry Cases & System Critique Framework

## 4.1 Sector-Specific Enterprise Architectures

- **Sri Lankan Apparel Exporter (Cost Leadership & Buyer Reliability):** Global brands transmit orders via **EDI**; **ERP** orchestrates costing, BOMs, and production planning; **IoT** sensors on sewing lines stream real-time machine downtime and throughput; **SCM** coordinates fabric mills and port freight forwarders; **BI** tracks line efficiency and margin per buyer.
- **Colombo IT / Professional Services Firm:** Relies heavily on **CRM** (sales pipeline, renewals), **Project & Resource Management** (consultant utilization), and **Finance/Billing** (time-and-materials invoicing) rather than heavy manufacturing modules.

## 4.2 Exam Framework: Critiquing & Recommending an ES Solution (`FOUN.FOIS.6`)

*Scenario: A growing Sri Lankan FMCG distributor supplies 2,000 retail outlets using paper sales orders, warehouse spreadsheets, and standalone accounting software, causing rising stock-outs, billing errors, and blind route margins.*
1. **Diagnose Business Problem & Processes:** Fragmented *Order-to-Cash* and *Inventory Management* caused by manual silos and missing single-source master data.
2. **Identify Options:** Compare **Cloud/SaaS ERP** (inventory + order + finance modules) + **mobile sales-force CRM** vs. on-premise ERP vs. best-of-breed point apps.
3. **Critique Trade-offs:** On-premise demands excessive CapEx and IT staff; heavy customisation delays rollout and complicates upgrades; uncleaned master data will break any new system.
4. **Recommend & Phase:** Deploy a **Cloud ERP** (vanilla core for finance, inventory, and distribution) paired with a lightweight mobile order-entry CRM for field reps in Phase 1, followed by **BI route-margin dashboards** in Phase 2—backed by master-data cleansing, rep training, and executive change sponsorship.

---

# Lecture Notes
![[IS2208 ISMS 04 Enterprise Systems and Information Flow.pptx]]
