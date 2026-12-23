This topic note establishes **cloud data architecture and protection engineering**—showing how **seven core data characteristics** dictate storage and tenancy choices, comparing **Block, File, Object, and SQL/NoSQL** data stores, distinguishing **replication from backup** via the **3-2-1 rule**, sizing **RPO/RTO disaster recovery tiers**, and designing around **data sovereignty** and **data gravity**.

---

# 1. Seven Data Characteristics That Drive Cloud Design

> *"Servers are now disposable. Data is not."*

While compute containers and VMs can be destroyed and rebuilt from IaC scripts in seconds, lost or corrupted customer data cannot. Before choosing a cloud database or storage service, architects must profile every dataset across **seven characteristics** (Kavis, Ch. 8) to determine **(a) single-tenant vs. multitenant isolation** and **(b) storage engine type**:

1. **Physical Characteristics:** Current geographic location, total size (migrating terabytes is its own project), ownership, sharing rights, and jurisdictional law.
2. **Performance Requirements:** **Real-time** ($<1\text{ s}$, web pages target $\le 0.5\text{ s}$ requiring RAM/caching), **near-real-time** ($1\text{–}2\text{ s}$), or **delayed** (batch jobs running seconds to monthly).
3. **Volatility:** **Static** (write-once/read-many: logs, receipts, sensor telemetry) vs. **Dynamic** (frequently mutated records suited to relational ACID engines).
4. **Volume:** Ingestion velocity changes architecture fundamentally ($1\text{ million rows/month}$ vs. $1\text{ million rows/minute}$).
5. **Regulatory Requirements:** **PII** and payment records require encryption in transit (TLS) and at rest (AES-256), often driving private or hybrid deployments.
6. **Transaction Boundaries:** Atomic multi-step units of work (e.g., booking flight + hotel + car rental—if one fails, partial bookings must roll back cleanly).
7. **Retention Period:** Mandatory lifespan (e.g., 7-year financial records kept online for 1 year and archived to cheap off-line storage for years 2–7).

## 1.1 Worked Classification: The Retailer Web Shop's Data

| Dataset | Access Speed | Volatility (Changes?) | Sensitivity | Retention Window |
| :--- | :--- | :--- | :--- | :--- |
| **Customer Accounts** | Real time | Occasionally | **High (PII)** | While active, then deleted or anonymized |
| **Orders & Payments** | Real time at checkout | Written once, rarely changed | **High (PII + Financial)** | Several years (statutory audit records) |
| **Product Photos** | Fast to serve (CDN) | Rarely | **None (Public)** | As long as product is sold |
| **Web Server Logs** | Delayed | Written once, read for analytics | **Partial (IP addresses = PII)** | Months |
| **Shopping Carts** | Real time | Constantly | **Low** | Hours or days |

> [!warning] Identical Speed $\neq$ Identical Risk
> Both **Shopping Carts** and **Payments** require real-time latency at checkout—yet losing a cart costs one transient sale, whereas losing a committed payment is an unacceptable financial and legal failure.

---

# 2. Cloud Storage Levels & Polyglot Persistence (SQL vs. NoSQL)

Cloud storage is provisioned on demand in fixed increments across **four abstraction levels**, accompanied by third-party security risk and cross-border legal exposure:

![[cloud_storage_and_321_backup.png]]

| Storage Level | Underlying Abstraction | Access Protocol / Interface | Cloud Trade-Off (AWS Example) |
| :--- | :--- | :--- | :--- |
| **1. Blocks** | Raw virtual disk volumes attached to a VM (lowest level, closest to hardware) | OS block device (`/dev/nvme0n1`) | **AWS EBS:** Ultra-fast random I/O ideal for database files, but lower built-in cross-AZ redundancy. |
| **2. Files** | Hierarchical files organized inside shared folders | Shared network filesystems (**NFS**, **SMB**) | Ideal for legacy lift-and-shift apps expecting mounted POSIX/Windows directories. |
| **3. Objects (Blobs)** | Unstructured payload + rich metadata stored as web resources | **REST over HTTP/HTTPS** (`GET`/`PUT` bucket URLs) | **AWS S3:** Virtually unlimited elasticity & $99.999999999\%$ durability for media/backups, but higher latency than block disks. |
| **4. Datasets** | Structured tables, documents, or key-value records | Database query engine (**SQL** or **NoSQL APIs**) | Managed transactional integrity or massive horizontal write scaling. |

## 2.1 Relational (SQL) vs. Non-Relational (NoSQL) & The Four NoSQL Families
*"You can build a house with a hammer, but if a nail gun is available, use it."* Never default blindly to a relational database for every dataset:

- **Relational (SQL):** Normalized tables with strict schema, **ACID transactions**, strong integrity, and rich joins—*ideal for orders, payments, and customer accounts*, but costlier and harder to scale out at extreme write volumes.
- **Non-Relational (NoSQL):** Loose or schema-less models built to **scale out horizontally** across commodity nodes—*ideal for clickstreams, telemetry, and logs*, trading away multi-table joins, strict transactions, and portability (often proprietary APIs).

| NoSQL Family | Data Structure | Ideal Workload | Production Examples |
| :--- | :--- | :--- | :--- |
| **Key-Value** | Unique key $\rightarrow$ opaque value | Massive high-speed writes, shopping carts, caching | **Redis**, **Amazon DynamoDB** |
| **Column-Family** | Dynamic column families added on the fly | High-volume time-series or partner feeds with varying fields | **Apache Cassandra** |
| **Document** | Self-describing documents (`JSON`, `XML`, `BSON`) | Heterogeneous event logs, product catalogs, profiles | **MongoDB**, **CouchDB** |
| **Graph** | Nodes and explicit relationship edges | Social networks, fraud rings, recommendation graphs | **Neo4j** |

## 2.2 Worked Case Study: Online Auction ("One System, Five Data Stores")
A single enterprise application should adopt **polyglot persistence**—selecting the optimal store *per dataset*, not per system:
- **User Registrations & Auction Listings** $\longrightarrow$ **Relational (SQL)** (real-time entry, integrity, complex queries).
- **Bids & Clickstream Events** $\longrightarrow$ **NoSQL Column Store** (massive write volume, slightly varying partner schemas).
- **Multi-Layer System Logs** $\longrightarrow$ **NoSQL Document Store** (combines heterogeneous JSON logs across tiers).
- **Videos, Images & Documents** $\longrightarrow$ **Object/File Storage + CDN** (large static media never belongs inside a database).
- **Payments, Refunds & Fees** $\longrightarrow$ **Relational (SQL)** (strict ACID financial integrity and auditability).

---

# 3. Consistency Models, Storage Tiering & The 3-2-1 Backup Rule

## 3.1 Strict Consistency (ACID) vs. Eventual Consistency (BASE)
When data is replicated across nodes for speed and fault tolerance, architects navigate the **ACID vs. BASE** trade-off (introduced in [[Cloud Architecture & Resilience]]):
- **Strict Consistency:** Every replica updates synchronously before acknowledging a write; reads *always* return the latest value—at the cost of higher latency and reduced availability during network partitions (**e.g., bank account balance**).
- **Eventual Consistency:** Replicas may briefly serve stale reads after a write, converging once network links heal—yielding higher speed and continuous availability (**e.g., product review count**).

## 3.2 Vertical Storage Tiering & Why Redundancy $\neq$ Backup
- **Cross-Storage Vertical Tiering:** Cloud providers automatically migrate aging data down cost tiers—from **Online Fast** (this year's orders on SSDs) $\rightarrow$ **Online Slower** (last year's statements) $\rightarrow$ **Off-line Cheap** (7-year financial archives on cold object/tape storage at a DR site).

> [!warning] Redundancy Is NOT Backup!
> **Redundant storage** (live replicas) keeps a service online when a disk or node fails—but a replica faithfully copies **accidental `DELETE` commands and ransomware encryption within milliseconds**. Only an **isolated, point-in-time backup** taken *before* corruption lets you rewind history. You need **both**: redundancy for availability, backups for recovery.

## 3.3 The 3-2-1 Backup Rule
1. Keep at least **3 copies** of critical data (primary + 2 backups).
2. Store backups on **2 different storage formats/media** (e.g., disk + object/tape).
3. Maintain at least **1 copy off-site in a different geographic region** (or **outside your primary cloud/SaaS vendor** to survive account-wide compromise or vendor lockouts).
- *Operational Pattern:* Run **daily full backups + intra-day incremental backups**, reading off a **database replica** so production queries never stall; on-premises servers can archive overnight to cloud object storage (**hybrid backup**).

---

# 4. Disaster Recovery (`RPO`, `RTO`) & Multi-Region Topologies

Before engineering failover, **business process owners (Finance, Sales, HR)—never IT alone—must define three targets** for each workload:
- **RPO (Recovery Point Objective):** Maximum acceptable *data loss* measured backward in time from disaster to the last good backup/sync (e.g., Zero for payments vs. 24 hours for monthly reports).
- **RTO (Recovery Time Objective):** Maximum acceptable *downtime* from disaster until service restoration (e.g., Minutes for checkout vs. Days for reporting).
- **Value of Recovery:** Business justification based on customer impact, revenue loss, and brand reputation.

![[dr_rpo_rto_and_sovereignty.png]]

## 4.1 Four Disaster Recovery Architectures

| Recovery Method | Secondary Site State | Cost | Typical RTO | Operational Mechanics |
| :--- | :--- | :---: | :---: | :--- |
| **1. Backup & Restore** | Backups stored only; zero compute running | **Lowest** | **Longest** (Hours–Days) | Provision infrastructure and restore backups only after disaster strikes. |
| **2. Active-Passive Cold** | IaC scripts & latest backups staged | **Low** | **Hours** | Relies on **Infrastructure as Code** ([[Cloud-Native Building Blocks]]) as the standby site; scripts spin up VMs on demand. |
| **3. Active-Passive Warm** | Database running & synced; app tier scaled down | **Higher** | **Minutes** | Warm standby DB can serve read-only reports during normal ops; app servers boot rapidly on failover. |
| **4. Active-Active Hot** | Full app & DB stack live in both locations | **Highest** | **Near Zero** | Both regions/zones serve live traffic simultaneously; seamless failover. |

## 4.2 Availability Zones vs. Regions vs. Multi-Cloud & Retailer Matrix
- **Multi-AZ (Same Region):** Protects against most historical outages (single-datacenter power/cooling/hardware faults) with low latency—yet remains vulnerable to shared control-plane bugs or regional natural disasters.
- **Cross-Region / Multi-Cloud:** Protects against whole-region disasters or single-provider outages, at the price of higher replication complexity, latency, cross-region **egress fees**, and foregoing proprietary provider services.

| Retailer System | Target RTO | Target RPO | Selected Recovery Architecture |
| :--- | :--- | :--- | :--- |
| **Web Shop Checkout** | Minutes | Near zero | **Hot** or **Warm** across Availability Zones |
| **Payment Records** | Hours | **Zero** | **Warm** (synchronous DB replication) + **3-2-1 backups** |
| **Product Photos** | Hours | 1 day | **Backup & restore** + cross-region object storage copy |
| **Monthly Sales Reports** | Days | 1 day | **Backup & restore** |
| **Staff Rosters** | 1 day | 1 day | **Active-passive cold** or **Backup & restore** |

---

# 5. Data Sovereignty, Compliance & Data Gravity

> **Data Sovereignty Axiom:** Data is legally subject to the laws of the **physical country where it is stored**—making cloud region selection a **legal compliance decision**, not merely a latency optimization.

## 5.1 Jurisdictional Exposure, Certifications & Architectural Patterns
- **Cross-Border Legal Reach:** Storing European citizen data in US datacenters can expose it to US statutes (e.g., US Patriot Act), and UK/EU laws or **Sri Lanka's Personal Data Protection Act (PDPA), No. 9 of 2022** strictly regulate where citizens' personal data may reside or travel.
- **Accountability & Certifications Invariant:** Regulators hold **the customer—never the cloud provider—legally responsible** for customer data breaches. A provider's **ISO 27001, PCI DSS, HIPAA, or SOX** certificate audits *only the underlying cloud infrastructure*; your engineering team must still implement application-layer controls to pass compliance audits.
- **Distributed Data Sovereignty Architecture:** Configure geo-fenced replication so protected data replicates strictly between permitted regions (e.g., `Region A` $\leftrightarrow$ `Region B`) and is **explicitly blocked** from prohibited regions (`Region C`), continuously verified by an **automated audit monitor** (or deploy onto local in-country providers where required).
- **Compliant Data Replication:** When datasets must cross borders (e.g., dev/test or global analytics), **strip, mask, or anonymize** restricted PII fields prior to replication.

## 5.2 Data Gravity & Egress Economics
- **Data Gravity:** Just as massive planets bend trajectories around them, massive datasets attract applications and services—moving terabytes across clouds is slow and costly, causing compute workloads to stay anchored where the data lives.
- **Egress Fine Print:** Cloud providers charge **egress fees** whenever data exits a region or cloud—and some even bill traffic when two servers in the *same* region communicate via public IPs rather than internal private addresses. Decide data placement **early**: it is the hardest architectural choice to reverse later.

---

# Lecture Notes
![[IS2212 - 08. Data in the Cloud.pdf]]
