- **Course Code** : IS2212
- **Course Name** : Cloud Infrastructure and Applications
- **Lecturers** : Kenneth Thilakarathna & Dilanga Harshani (UCSC)

#Lesson-Plan 

> [!important] Goal
> This course traces the architectural and operational evolution of enterprise IT—following a retail enterprise's real-world transition from traditional on-premises datacenters, through server virtualization, to modern cloud-native infrastructures. Students master distributed computing foundations, cloud service models (IaaS, PaaS, SaaS), elasticity, infrastructure automation, and resilient cloud architecture.

---

# The specific objectives of the module include:

- **Traditional Datacenter Architecture & Limitations:** Deconstructing facilities (TIA-942), computing, storage (SAN/NAS), networking fabrics, and analyzing the financial and operational trade-offs of fixed-capacity planning (CapEx vs OpEx).
- **Virtualization & Hypervisor Mechanics:** Evaluating Type 1 (bare-metal) and Type 2 (hosted) hypervisors, container-level virtualization, server consolidation economics, and hardware abstraction boundaries.
- **Foundations & Core Characteristics of Cloud Computing:** Understanding the NIST SP 800-145 definition and the six core cloud characteristics (on-demand self-service, ubiquitous access, multitenancy, rapid elasticity, measured service, resiliency).
- **Cloud Delivery & Service Models:** Analyzing IaaS, PaaS, and SaaS stacks, ownership boundaries, the shared responsibility model, and strategic migration trade-offs.
- **Scalability, Resilience & Cloud Mindset:** Differentiating vertical scaling (scale-up) from horizontal scaling (scale-out), architectural statelessness, and shifting from procurement to service-oriented operations.

---

# Topic Covered

### Part 1: Datacenter Foundations, Virtualization & Service Models

1. [[Life in the Datacenter]]
	- **The Retailer Case Study:** The Black Friday traffic surge, server saturation, and systemic outage mechanics.
	- **The Three Datacenter Layers:** Facilities (power, UPS, cooling, fire suppression, TIA-942), Hardware (servers, SAN/NAS, switches, routers), and Software.
	- **Operational Realities & The Dev/Ops Wall:** Siloed organizational teams, ticket-driven handoffs, and release friction.
	- **Capacity Planning & Economics:** Forecasting demand years in advance, CapEx vs OpEx, and the mathematical cost of idle vs insufficient capacity.
	- **Intermediary Solutions:** Colocation, managed hosting, and traditional outsourcing ownership matrices.

2. [[From Virtual Machines to the Cloud]]
	- **Virtualization Fundamentals:** Hardware abstraction, hypervisors, server consolidation economics, and resource replication.
	- **Virtualization Taxonomy:** Type 1 (Bare-Metal) vs Type 2 (Hosted) vs OS-level Containerization (Docker/Kubernetes).
	- **The Limits of Virtualization:** What hypervisors solved vs what remained broken (lack of self-service, fixed host pools, upfront CapEx).
	- **Defining Cloud Computing:** The NIST SP 800-145 framework and the six cloud characteristics.
	- **Scaling Architectures:** Vertical scaling (Scale Up) vs Horizontal scaling (Scale Out) trade-offs.
	- **The Mindset Revolution:** Shifting from IT procurement to dynamic cloud service consumption ("thinking in the first derivative").

3. [[Cloud Service Models]]
	- **Cloud Roles & Relationships:** Cloud Provider, Cloud Consumer, Cloud Broker, Cloud Service Owner, and Cloud Resource Administrator.
	- **Trust & Organizational Boundaries:** Overlapping trust zones in multi-tenant cloud environments.
	- **The 7-Layer Application Stack:** Facilities, storage/network, virtualization, OS, runtime, data, and application.
	- **The Shared Responsibility Model:** "Who manages what?" across On-premises, IaaS, PaaS, and SaaS ("Data is always the customer's concern").
	- **Deep-Dive into IaaS, PaaS, and SaaS:** Technical capabilities, consumer decisions, benefits, trade-offs, and enterprise retailer fit.
	- **Control vs. Convenience:** The fundamental trade-off spectrum and multi-model service composition.

4. [[Cloud Deployment Models]]
	- **The Four Deployment Models:** Public, Private, Multicloud, Community, and Hybrid cloud taxonomies and trade-offs.
	- **The Governance Axiom:** Service models define what you rent; deployment models define where and for whom.
	- **Physical Cloud Topology:** Global Regions, Availability Zones (AZs), and Edge Locations / CDN caching points.
	- **Hybrid Cloud Mechanics & Cloud Bursting:** Legacy inertia, low-latency factory/warehouse edge needs, and the hybrid operational tax.
	- **Architectural Reality (Stage vs. Destination):** Phased transitional stepping stone vs. permanent hybrid equilibrium.
	- **System-First Decision Framework:** Kavis 4-step discovery methodology, the 6 driving decision criteria, and rule-of-thumb flowchart.
	- **Multi-Criteria Weighted Scoring Matrix:** Mathematical evaluation model ($\sum w_i \times s_i$) and the Retailer Payroll worked case study.
	- **Real-World Case Study (NOAA):** Rapid 25,000-user government SaaS migration analysis (Pressure, Removed, Not Solved).
	- **Strategic Enterprise Workload Placement:** Architectural mapping for web shop, inventory, payroll, payments, analytics, and photo storage.

### Part 2: Cloud Economics, Elasticity & Resilience

5. [[Cloud Costs, Pricing & FinOps]]
	- **CapEx vs. OpEx & Hidden TCO:** Capital vs. operational spending, Cost of Capital, Sunk, Integration, and Lock-In costs, plus Peaky vs. Flat load simulations.
	- **Meters, Pricing & Serverless:** Virtual servers, storage, network egress, On-Demand vs. Committed vs. Spot, Lambda `GB-second` breakeven economics, Obama 2012 vs. 37signals cases.
	- **Cloud FinOps & Unit Economics:** Eliminating the "Supermarket Effect" across Engineering, Finance & Business via Usage $\times$ Rate levers, mandatory resource tags, and Cost per Order metrics.

6. [[Cloud Architecture & Resilience]]
	- **Hosting vs. Cloud-Native (`IDEAL`):** Isolated state, Distribution, Elasticity, Automated management, and Loose coupling across five workload shapes and Cloud Bursting.
	- **Statelessness, Load Balancing & REST:** Solving the shopping cart bottleneck via external state stores, REST's 6 constraints, Uniform HTTP Contracts, and ACID vs. BASE consistency.
	- **Multitenancy & Resilience Engineering:** Total Isolation vs. Data Isolation vs. Data Segregation, Multi-Single-Tenancy containers, Robust/Resilient/Antifragile maturity, MTBF vs. MTTR, and Active-Active vs. Active-Passive failover.

### Part 3: Cloud-Native Building Blocks & Cloud Data Architecture

7. [[Cloud-Native Building Blocks]]
	- **Compute Execution Continuum:** Contrasting Virtual Servers, Containers (lightweight namespace/kernel sharing), and Serverless (FaaS) across isolation, startup latency, and workload fit.
	- **Immutable Containers & Orchestration:** `Dockerfile` layering, registries, immutability invariant, Kubernetes self-healing/rolling updates, and avoiding resume-driven architecture.
	- **Serverless & Event-Driven Pipelines:** Stateless FaaS economics, scale-to-zero trade-offs, and retailer workload placement.
	- **Infrastructure as Code (IaC) & Disposability:** Declarative idempotency, Provisioning (Terraform) vs. Config Management (Ansible), Pets vs. Cattle rebuild culture, SRE error budgets, and the **FROSST** cloud-readiness rubric.

8. [[Data in the Cloud]]
	- **Seven Data Characteristics:** Physical location, performance, volatility, volume, regulations, transaction boundaries, and retention driving storage & tenancy decisions.
	- **Storage Levels & Polyglot Persistence:** Block (EBS), File (NFS/SMB), Object (S3), and SQL vs. NoSQL families (Key-Value, Column, Document, Graph) in the "One System, Five Data Stores" case.
	- **Consistency, Tiering & 3-2-1 Backups:** Strict (ACID) vs. Eventual (BASE) replication, vertical storage tiering, why replication is not backup, and the 3-2-1 rule.
	- **Disaster Recovery & Data Sovereignty:** Business-defined RPO/RTO across Backup/Restore, Cold, Warm, and Hot topologies, Sri Lanka PDPA/GDPR jurisdictional boundaries, and Data Gravity.
