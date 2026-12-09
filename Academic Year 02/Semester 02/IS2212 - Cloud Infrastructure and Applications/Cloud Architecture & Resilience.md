This topic note establishes **cloud-native architectural engineering** and **resilience design**—contrasting legacy lift-and-shift hosting with **IDEAL** cloud properties, differentiating scalability from true elasticity, resolving stateful bottlenecks via **stateless load balancing** and **RESTful APIs**, comparing **ACID vs. BASE** consistency, structuring **multitenancy**, and designing failover topologies to minimize MTTR.

---

# 1. Hosting vs. Cloud-Native Engineering ("IDEAL" Properties)

Simply migrating a monolithic on-premises web shop onto cloud virtual machines unchanged (*lift-and-shift* or **"forklifting"**) constitutes **hosted infrastructure**, not true cloud computing. When Black Friday surges hit a forked legacy system, fixed databases lock, memory-bound sessions saturate, and checkouts crash despite "unlimited" cloud capacity.

![[cloud_elasticity_stateless_and_rest.png]]

## 1.1 The Five "IDEAL" Properties of Cloud Applications
1. **Isolated State (`I`):** Compute nodes hold no local session memory; authoritative application state lives exclusively inside externalized, dedicated data stores.
2. **Distribution (`D`):** Monolithic binaries decompose into independent components distributed cleanly across multiple physical hosts and zones.
3. **Elasticity (`E`):** Capacity expands automatically (**scale out**) during demand surges and contracts (**scale in**) during troughs so you never pay for idle servers.
4. **Automated Management (`A`):** Provisioning, decommissioning, and self-healing replacement run entirely via software control loops rather than manual operator tickets.
5. **Loose Coupling (`L`):** Services communicate across well-defined interfaces with minimal interdependence, allowing one component to upgrade or fail without cascading outages.

## 1.2 Workload Shapes, Scaling Mechanics & Elasticity
Application demand manifests across five distinct temporal curves: **Static** (constant baseline—fixed servers suffice), **Periodic** (predictable lunch-hour/month-end peaks), **Once-in-a-Lifetime** (product launch/election spike), **Unpredictable** (viral random bursts), and **Continuously Changing** (steady secular growth or decay).

- **Vertical Scaling (*Scale Up / Down*):** Upgrading a single host from 2 CPUs to 4 CPUs. Simple to adopt without code rewrites, yet hits strict hardware ceilings and usually requires **server reboot downtime**.
- **Horizontal Scaling (*Scale Out / In*):** Adding parallel commodity server replicas ($A \rightarrow A, B, C$). Unbounded by single-box hardware limits, enabling automated zero-downtime replication in the cloud.
- **Scalability vs. Elasticity:** A system is *scalable* if adding hardware increases throughput; it is truly **elastic** only when resources are *automatically added AND removed rapidly* to match live load—executing via **Dynamic Horizontal Scaling**, **Dynamic Vertical Scaling**, or **Dynamic Relocation** to less crowded hosts.
- **Automated Scaling Listener & Guardrails:** An ingress telemetry monitor tracks utilization against customer-defined rules (e.g., *"If average CPU $> 80\%$ for $60\text{ s}$, add 1 node; if $< 15\%$ for $60\text{ s}$, terminate 1 node"*) capped by an **explicit maximum instance ceiling** to stop runaway bugs from bankrupting the FinOps budget.
- **Cloud Bursting (Hybrid Elasticity):** Keeps base daily capacity running on private on-premises servers while maintaining pre-staged cloud templates that activate (*burst out*) above load thresholds and terminate (*burst in*) once peaks subside (cross-referenced in [[Cloud Deployment Models]]).

---

# 2. Load Balancing, Statelessness & RESTful Services

## 2.1 Load Balancers & The Shopping Cart Problem
A **Load Balancer** (implemented as hardware appliances, network switches, NGINX/HAProxy software, or managed cloud services like AWS ALB) presents a single unified IP/DNS endpoint to users while routing traffic across healthy servers via **Round Robin**, **Asymmetric Distribution** (favoring larger nodes), **Workload Prioritization**, or **Content-Aware Routing** (`/api/pay` vs `/images/`). It simultaneously drives elastic auto-scaling using request counts and evicts unresponsive nodes during failures.

> [!warning] The Stateful Server Failure Mode
> If a web server stores shopping carts locally in RAM (**Stateful**), a subsequent HTTP request routed by the load balancer to Server B finds an **empty cart**—and if Server A crashes or scales down cleanly, the customer's cart vanishes forever! Switching legacy stateful apps to stateless architectures often proves costlier than rebuilding cloud-native services from scratch.

- **The Stateless Remedy:** Web/API nodes process each incoming request independently and immediately discard local memory (*"fire and forget"*). Authoritative session/cart state moves externally into shared distributed caches (Redis, DynamoDB) or encrypted client tokens, allowing *any* node to answer *any* request and scale up or crash cleanly.

```python
# STATELESS CART ARCHITECTURE: Decoupling Session State into Shared Redis Store
def add_to_cart_stateless(user_id: str, sku: str, redis_client):
    """
    Any horizontally scaled API server behind a load balancer can process this safely.
    No cart data ever resides inside local web server RAM.
    """
    cart_key = f"cart:{user_id}"
    redis_client.hincrby(cart_key, sku, 1)
    redis_client.expire(cart_key, 86400)  # 24-hour TTL
    return {"status": "added", "cart": redis_client.hgetall(cart_key)}
```

## 2.2 RESTful Services & Distributed Consistency (ACID vs. BASE)
Cloud architectures interact uniformly via **RESTful APIs** governed by six architectural constraints:
1. **Client-Server Separation** (decouples UI from backend storage across Web, iOS, and Android).
2. **Stateless Protocol** (*Car GPS Analogy:* If you turn off the car for lunch and restart later, passing your explicit destination/waypoint links lets any server resume your route seamlessly).
3. **Cacheability** (explicit freshness metadata eliminates redundant computation).
4. **Uniform Interface (Contract):** Standard HTTP verbs operate uniformly over named resource URIs (`GET /products/1042`, `POST /orders`, `PUT /orders/77`, `DELETE /orders/77`) exchanging JSON/XML representations.
5. **Layered System** (proxies, caches, gateways sit transparently in path).
6. **Code on Demand** *(optional)* (returning executable scripts cleanly).

| Property | **ACID** *(Legacy On-Premises)* | **BASE** *(Distributed Cloud Systems)* |
| :--- | :--- | :--- |
| **Acronym Expansion** | **A**tomicity, **C**onsistency, **I**solation, **D**urability | **B**asically **A**vailable, **S**oft state, **E**ventually consistent |
| **Consistency Promise** | Reads reflect committed transactions immediately everywhere. | Service stays online amid network splits; replicas converge **eventually**. |
| **Network Assumption** | Single failure-free partition across the entire transaction. | Network partitions, packet drops, and node restarts occur routinely. |
| **Migration Impact** | Moving ACID-dependent monoliths unchanged risks stale reads unless reconciliation (*"balancing the till"*) runs periodically. |

---

# 3. Multitenancy Isolation Strategies

Inspired by an **apartment building** sharing common plumbing, corridors, and electrical infrastructure without building separate houses per resident, a **Multitenant Application** serves numerous independent organizations (**tenants**) from unified software infrastructure—delivering customized UI, rules, and isolated data views while preserving hardware efficiency. *(Unlike **Virtualization**, which gives each guest a separate isolated OS, multitenancy shares one unified application runtime).*

![[multitenancy_strategies_and_resilience_spectrum.png]]

- **Six Core Tenant Expectations:** **Usage Isolation** (no noisy neighbor slowdowns), **Data Security** (zero cross-tenant leaks), **Independent Recovery** (per-tenant backup/restore), **Seamless Upgrades** (shared patches without regression), **Scalability**, and **Metered Usage Billing**.

| Separation Strategy | Shared vs. Dedicated Layers | Advantages | Operational Risks / Trade-Offs | Enterprise Workload Mix |
| :--- | :--- | :--- | :--- | :--- |
| **1. Total Isolation** *(Silo / Single-Tenant)* | Dedicated App Stack + Dedicated Database per tenant | Maximum security, compliance separation, isolated upgrades | Most expensive; highest administrative maintenance overhead | Flagship enterprise retailer with thousands of physical stores |
| **2. Data Isolation** *(Bridge)* | Shared Web/App Servers + **Separate DB per tenant** | Strong data isolation, independent per-tenant backups & scaling | Moderate infra cost; app releases must preserve backward schema support | Mid-to-large B2B customers requiring strict data separation |
| **3. Data Segregation** *(Pool)* | Shared App Servers + **Shared DB** (row `TenantID` or schema) | Lowest cost per tenant; highest resource reuse & fast onboarding | Highest noisy-neighbor risk; a single missing `WHERE TenantID = ?` causes a breach! | Hundreds of small SMB retail chains on budget tiers |

> [!tip] Modern Shift: "Multi-Single-Tenancy" via Containers
> Cloud automation, lightweight Linux **Containers (Docker)**, and **Orchestrators (Kubernetes)** spin isolated per-tenant instances in seconds instead of days. This enables **Multi-Single-Tenancy**: each customer runs a cleanly isolated runtime free of complex in-app multi-tenant query filtering, while the underlying physical server hardware remains efficiently shared beneath.

---

# 4. Designing for Failure & Resilience Engineering

> *"Don't blame the cloud provider—blame the single-zone architecture."*

Even a robust single Availability Zone promising **$99.95\%$ uptime** permits roughly **4.38 hours of downtime per year**—costing an average mid-size enterprise roughly **$\$5{,}000\text{ per minute}$ ($\sim\$1.2\text{ million/year}$)**. Deploying production workloads across multiple **Availability Zones (AZs)** and geographic **Regions** eliminates single-zone outages.

## 4.1 Availability Math: MTBF vs. MTTR
System availability hinges on two reliability metrics:
- **MTBF (Mean Time Between Failures):** Average operational duration before a hardware/software failure occurs.
- **MTTR (Mean Time To Repair):** Elapsed time required to detect failure, fail over, and restore healthy operations.

$$\text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$$

- **Engineering Leverage:** Raising uptime from $99.95\%$ to $99.99\%$ requires cutting annual downtime **5x**. Engineering commodity hardware to last $5\times$ longer (raising MTBF from $50{,}000\text{ h}$ to $250{,}000\text{ h}$) is astronomically expensive; automating instant recovery to cut **MTTR** by $5\times$ achieves the exact same availability cheaply!

## 4.2 Maturity Spectrum & Failover Topologies

| Maturity Level | Philosophy & Motto | Primary Mechanism | Mental Analogy |
| :--- | :--- | :--- | :--- |
| **Robust** | Prevent failure (*"Hope for the best"*) | Over-engineering, rigid upfront planning & verification | A medieval castle built with massive stone walls |
| **Resilient** | Recover from failure (*"Prepare for the worst"*) | Multi-AZ redundancy, statelessness & automated self-healing | A sprawling estate where losing one cottage shifts staff smoothly to another |
| **Antifragile** | Invite & strengthen from failure (*"Bring it on!"*) | Controlled fault injection (**Chaos Engineering**, e.g., Netflix Chaos Monkey) | A disciplined fire brigade training live inside controlled real fires |

> [!warning] Never Jump Prematurely to Chaos Engineering
> Do not attempt **Antifragile** fault injection until your architecture is genuinely **Resilient**. Breaking production servers without automated multi-zone failover and rehearsed recovery runbooks is simply setting fire to a building without a fire brigade!

- **Active-Active Failover:** Multiple identical stateless replicas run simultaneously behind a Load Balancer across separate AZs. If any instance fails health probes, traffic drains instantly onto healthy peers with near-zero disruption.
- **Active-Passive Failover:** One active primary serves live workload while a minimal warm standby node continuously replicates state in sync; upon primary failure, DNS/VIP switches traffic onto the newly promoted standby.

## 4.3 Back to Black Friday: Six-Step Architectural Remediation Order
1. **Externalize Session State:** Move shopping carts out of web server memory into replicated Redis/NoSQL stores.
2. **Place a Load Balancer Upfront:** Route shoppers dynamically across redundant stateless instances.
3. **Configure Bounded Elasticity:** Deploy Automated Scaling Listeners with CPU/request triggers *plus* upper spend caps.
4. **Distribute Across Multiple AZs:** Span compute and load balancing across two or more Availability Zones.
5. **Configure Redundant Database Failover:** Deploy synchronous Multi-AZ primary/standby database replication.
6. **Rehearse Failure Drills:** Test failover transitions cleanly *before* Black Friday traffic hits live checkouts.

---

# Lecture Notes
![[IS2212 - 06. Architecture and Resilience.pdf]]
