This topic note examines strategic alignment between organizational strategy and Information Systems, detailing Porter's Competitive Forces and Generic Strategies, distinguishing IS strategy ("what") from IT strategy ("how"), applying the Henderson–Venkatraman Strategic Alignment Model, linking IS to Porter's Value Chain, the Balanced Scorecard, and the Resource-Based View (VRIN), and executing IS strategic planning with McFarlan's Application Portfolio Grid and COBIT governance.

---

# 1. Business Strategy & The Imperative of IS–Business Alignment

Most large-scale IS failures are **strategic rather than technical**: systems execute code flawlessly yet fail to deliver business value because they solve the wrong problem or ignore competitive priorities.

- **Costs of Misalignment:** Scope churn and delayed deliveries, technically sound but unused applications ("shelfware"), poor managerial visibility, shadow IT workarounds, duplicated expenditures, and eroded competitive positioning.
- **Levels of Business Strategy:**
  - **Corporate Strategy:** Defines overall portfolio scope and which industries to enter (e.g., a diversified conglomerate expanding into private healthcare).
  - **Business Unit Strategy:** Defines how an individual unit competes within its market (e.g., a resort division competing on personalized guest experience).
  - **Functional Strategy:** Marketing, HR, finance, and IS strategies that execute and occasionally reshape higher-level strategies.

## 1.1 Porter's Generic Strategies & Five Forces

| Competitive Strategy (Porter, 1985) | Core Strategic Logic | Representative IS Enablers |
| :--- | :--- | :--- |
| **Cost Leadership** | Achieve the lowest industry cost across a broad market. | Automated ERP workflows, customer self-service portals, RPA back-office processing. |
| **Differentiation** | Offer unique, premium value customers willingly pay more for. | Hyper-personalized CRM, seamless omnichannel mobile apps, predictive service. |
| **Cost Focus** | Achieve lowest cost within a narrow market niche. | Lean, cloud-native SaaS tools with minimal IT overhead. |
| **Differentiation Focus** | Deliver tailored excellence to a specialized segment. | Specialized vertical CRM, niche clinical or wealth-management analytics. |

**IS Impact on Porter's Five Forces (1979):**
- **Threat of New Entrants:** Raises barriers through capital scale, proprietary data moats, and platform network effects.
- **Bargaining Power of Suppliers:** E-procurement portals and global supplier marketplaces widen sourcing options and reduce lock-in.
- **Bargaining Power of Buyers:** Loyalty ecosystems and integrated CRM switching costs increase customer retention.
- **Threat of Substitutes:** Value-added digital services make core offerings harder to replace with low-cost alternatives.
- **Competitive Rivalry:** Real-time BI analytics and faster time-to-market compress competitive response cycles.

## 1.2 IS Strategy vs. IT Strategy

| Dimension | IS Strategy ("What") | IT Strategy ("How") |
| :--- | :--- | :--- |
| **Orientation** | **Business-oriented:** Information flows, business processes, and decision support. | **Technology-oriented:** Infrastructure, cloud platforms, networks, and technical standards. |
| **Core Question** | *Which applications and capabilities deliver strategic business value?* | *How should systems be engineered, hosted, secured, and operated?* |
| **Primary Ownership** | Jointly owned by business executives and IS leadership. | Owned primarily by the IT / Technology function. |

---

# 2. The Henderson–Venkatraman Strategic Alignment Model (HVM)

Proposed by Henderson and Venkatraman (1993), the **Strategic Alignment Model (SAM)** asserts that alignment is a continuous process requiring synchronization across two axes and four organizational domains:

![Henderson-Venkatraman Strategic Alignment Model & McFarlan Portfolio Grid](Images/strategic_alignment_and_portfolio.png)

- **Vertical Axis — Strategic Fit:** Aligning external market positioning (**Business Strategy** / **IT Strategy**) with internal operational capabilities (**Organisational Infrastructure & Processes** / **IS Infrastructure & Processes**).
- **Horizontal Axis — Functional Integration:** Bridging the **Business Domain** and the **IT/IS Domain** at both strategic and operational levels.

## 2.1 Four Alignment Perspectives

| Alignment Perspective | Driver $\rightarrow$ Pivot $\rightarrow$ Impact | Executive / Manager Role | Diagnostic Scenario Example |
| :--- | :--- | :--- | :--- |
| **1. Strategy Execution** | $\text{Business Strategy} \rightarrow \text{Org. Infra} \rightarrow \text{IS Infra}$ | **Strategy Formulator:** Defines business direction; IS implements supporting systems. | Retailer expands nationwide $\rightarrow$ redesigns logistics $\rightarrow$ deploys WMS/ERP. |
| **2. Technology Transformation** | $\text{Business Strategy} \rightarrow \text{IT Strategy} \rightarrow \text{IS Infra}$ | **Technology Architect:** Translates business vision into modern technical architecture. | Retailer commits to omnichannel growth $\rightarrow$ adopts cloud-native APIs $\rightarrow$ rebuilds e-commerce. |
| **3. Competitive Potential** | $\text{IT Strategy} \rightarrow \text{Business Strategy} \rightarrow \text{Org. Infra}$ | **Business Visionary:** Leverages emerging tech to invent new business models. | Bank adopts cloud/e-KYC $\rightarrow$ launches instant digital-only banking $\rightarrow$ reshapes branch roles. |
| **4. Service Level** | $\text{IT Strategy} \rightarrow \text{IS Infra} \rightarrow \text{Org. Infra}$ | **Prioritiser:** Focuses on building a world-class internal IT service organization. | IT establishes cloud SLA standards and DevOps pipelines $\rightarrow$ accelerates internal unit delivery. |

> [!important] Alignment Is a Verb, Not a Noun
> Strategic alignment is never permanently "finished." Whenever markets shift, new regulations emerge (e.g., PDPA), or disruptive technology arrives, managers must re-run the HVM diagnosis across all four domains to pinpoint the weakest link.

---

# 3. Value Chain, Balanced Scorecard & Resource-Based View (RBV)

## 3.1 Porter's Value Chain & IS Integration

IS generates margin by improving coordination, eliminating manual hand-offs, and accelerating information velocity across both **Primary** and **Support** activities:

- **Support Activities (Cross-Cutting Enablers):**
  - *Firm Infrastructure:* ERP financial ledgers and executive BI dashboards.
  - *Human Resource Management:* HRIS, payroll, and digital e-learning platforms.
  - *Technology Development:* CAD engineering suites and R&D collaboration portals.
  - *Procurement:* E-procurement portals and automated supplier tendering.
- **Primary Activities (Customer Value Creation):**
  - *Inbound Logistics:* Warehouse Management Systems (WMS) and supplier EDI.
  - *Operations:* Material Requirements Planning (MRP) and Manufacturing Execution Systems (MES).
  - *Outbound Logistics:* Transportation Management Systems (TMS) and real-time GPS tracking.
  - *Marketing & Sales:* CRM pipelines, personalization engines, and e-commerce storefronts.
  - *Service:* Omnichannel help desks and field-service dispatch tools.

## 3.2 Kaplan & Norton's Balanced Scorecard (BSC)

The **Balanced Scorecard** translates abstract corporate strategy into concrete, measurable KPIs across four balanced perspectives—where **IS both supplies the underlying telemetry and is itself governed by performance metrics**:

| BSC Perspective | Core Strategic Question | Hospitality Group Objective Example | Metric (KPI) | Required IS Data Source |
| :--- | :--- | :--- | :--- | :--- |
| **Financial** | How do we look to shareholders? | Grow revenue per available room. | $\text{RevPAR}$ | Property Management System (PMS) & BI. |
| **Customer** | How do customers perceive us? | Delight guests and build loyalty. | Review score, repeat stay rate | CRM & online review aggregators. |
| **Internal Processes** | What operational processes must we excel at? | Deliver frictionless arrival. | Average check-in cycle time | PMS timestamps & mobile check-in logs. |
| **Learning & Growth** | Can we sustain improvement and innovation? | Build digitally fluent staff. | $\%$ of staff certified | HRIS & corporate e-learning LMS. |

## 3.3 The Resource-Based View (RBV) & VRIN Criteria

Grounded in Barney (1991), the **Resource-Based View** argues that commoditized hardware and off-the-shelf software cannot sustain long-term competitive advantage because rivals can buy the exact same license tomorrow. Sustained advantage requires building organizational IS capabilities that satisfy **VRIN**:
- **Valuable:** Exploits market opportunities or neutralizes competitive threats.
- **Rare:** Possessed by few current or potential competitors.
- **Inimitable:** Path-dependent, socially complex, and hard to copy (e.g., clean integrated data assets, analytical culture, and cross-functional workflows).
- **Non-Substitutable:** Cannot be easily replaced by an alternative capability.

> [!tip] Strategic Aphorism
> *"Technology can be bought. Capability has to be built."*

---

# 4. IS Strategic Planning & McFarlan's Portfolio Grid

**IS Strategic Planning (ISSP)** is the structured managerial process that translates business strategy into a prioritized **$3\text{--}5\text{ year}$ roadmap**—balancing transformative new investments against "keeping the lights on" for core legacy operations.

## 4.1 Six-Step Iterative ISSP Lifecycle

1. **Understand Business Strategy:** Audit corporate goals, competitive drivers, and environmental forces via **SWOT** and **PEST(LE)** (e.g., PDPA compliance, instant digital payment rails).
2. **Assess Current IS (AS-IS):** Inventory the existing application portfolio, technical debt, integration gaps, and user pain points.
3. **Define Target Architecture (TO-BE):** Blueprint future capabilities, data architecture, and cloud/integration standards.
4. **Gap Analysis & Prioritisation:** Evaluate candidate initiatives on strategic value vs. implementation effort using portfolio grids.
5. **Roadmap & Business Cases:** Sequence initiatives across horizons with capital budgets, ROI/NPV projections, and named sponsors.
6. **Govern & Review:** Monitor benefits realization and re-plan annually or upon major strategic pivots.

## 4.2 McFarlan's Application Portfolio Grid

McFarlan (1984, extended by Ward & Peppard) classifies enterprise applications along **Current Operational Importance** and **Future Strategic Importance**, ensuring organizations do not apply identical governance to experimental pilots and mission-critical ledgers:

| Quadrant | Current Importance | Future Strategic Importance | Example Application | Recommended Management Approach |
| :--- | :---: | :---: | :--- | :--- |
| **Strategic** | High | High | Omnichannel mobile banking app. | **Invest & Innovate:** Dedicated product teams, rapid iteration, executive sponsorship. |
| **High Potential** | Low | High | Generative AI customer-service chatbot pilot. | **Experiment & Fail Fast:** Time-boxed R&D budgets, controlled pilots, promote or kill. |
| **Key Operational** | High | Lower (Baseline) | Core banking ledger; central ERP. | **Protect & Control:** Maximize uptime SLAs, reliability, security, and cost discipline. |
| **Support** | Low | Lower | Staff expense-claim portal; office utilities. | **Standardise & Economise:** Buy cheap off-the-shelf SaaS; avoid custom development. |

---

# 5. Industry Cases, Governance & Continuous Alignment

## 5.1 Alignment in Practice: Banking vs. E-Commerce

- **Commercial Banking Alignment:** Expanding retail reach without costly physical branches drives digital onboarding with **e-KYC**, mobile apps, and agent banking; **CBSL/AML compliance** mandates integrated risk reporting inside core banking; cost-to-income reduction drives **RPA** in back-office reconciliation; customer experience drives **omnichannel CRM**.
- **Sri Lankan E-Commerce Alignment:** Seasonal demand spikes (e.g., Sinhala & Tamil New Year *Avurudu* and year-end sales) require **elastic cloud auto-scaling**, **real-time behavioral pricing/recommendations**, and **API-integrated courier tracking** for cash-on-delivery fulfillment.

## 5.2 Managerial Translation & IS Governance (COBIT)

- **Bridging the Communication Gap:** Business and IT frequently speak incompatible vocabularies; managers must act as **translators** who frame technical capabilities in terms of revenue, risk, and customer outcomes.
- **IS Governance (e.g., COBIT):** Governance defines **decision rights** (who approves investments and architectural standards), **accountability** (who answers for post-go-live benefits), and **oversight** (steering committees, stage-gate reviews, and independent audits)—balancing strict risk control with agile innovation.

---

# Lecture Notes
![[IS2208 ISMS 03 IS Business Alignment and Strategic Planning.pptx]]
