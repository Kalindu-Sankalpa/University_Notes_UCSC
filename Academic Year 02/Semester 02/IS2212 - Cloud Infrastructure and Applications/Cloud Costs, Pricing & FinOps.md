This topic note analyzes **cloud infrastructure economics**—distinguishing capital expenditure (CapEx), operational expenditure (OpEx), and hidden Total Cost of Ownership (TCO) factors; comparing On-Demand, Committed, Spot, and Serverless pay-per-execution billing; contrasting the Obama 2012 campaign against 37signals' cloud exit; and establishing **Cloud FinOps** accountability via mandatory tagging and unit economics.

---

# 1. CapEx vs. OpEx & Total Cost of Ownership (TCO)

Following the regional and deployment model selection examined in [[Cloud Deployment Models]], organizations must evaluate financial sustainability across the full lifecycle of a system (**Total Cost of Ownership**).

- **Capital Expenditure (CapEx) — Own Datacenter:** Requires massive upfront cash outlays for servers, SAN/NAS storage arrays, networking hardware, facility cooling/power infrastructure, and perpetual software licenses—coupled with fixed ongoing electricity, floor space, maintenance, and staffing costs regardless of whether machines run at $100\%$ load or sit idle.
- **Operational Expenditure (OpEx) — Cloud Infrastructure:** Eliminates upfront hardware purchasing (incurring only modest initial migration and integration labor) and transforms spending into **variable pay-per-use operating expenses** that expand and contract with consumption.

![[cloud_tco_pricing_and_serverless_economics.png]]

## 1.1 Four Hidden Costs Frequently Omitted from TCO Models
1. **Cost of Capital:** The financing interest or missed investment opportunity cost incurred when tying up large sums of cash in multi-year hardware purchases upfront.
2. **Sunk Costs:** Capital already spent on existing on-premises datacenters and depreciation schedules that cannot be refunded upon cloud migration.
3. **Integration Costs:** Ongoing engineering effort required to test, secure, and bridge cloud-hosted applications with legacy systems remaining on premises.
4. **Lock-In (Switching) Costs:** Financial and architectural friction—especially hefty data egress fees and proprietary API rewrites—incurred if migrating away from a cloud vendor later.

## 1.2 The Golden Rule: Load Shape Decides
Consider a retail web shop requiring **30 servers** on 5 peak sales days per year and only **5 servers** during the remaining 360 days (owned server hardware amortized over 4 years at $\$4,000$/server plus $\$15,000$/yr power/space/maintenance; cloud VMs billed at $\$0.20$/server-hour):

$$\text{Peaky Cloud Hours} = (5 \times 8{,}760\text{ h}) + (25 \times 24\text{ h} \times 5\text{ days}) = 46{,}800\text{ server-hours/yr}$$
$$\text{Flat Cloud Hours} = 30 \times 8{,}760\text{ h} = 262{,}800\text{ server-hours/yr}$$

| Cost Dimension | Peaky Workload (5 Peak Days) | Flat Constant Workload (30 Servers 24/7) |
| :--- | :---: | :---: |
| **Own Datacenter (Hardware CapEx $\div$ 4 yrs)** | $\$30{,}000$ | $\$30{,}000$ |
| **Own Datacenter (Power, Space & Maint.)** | $\$15{,}000$ | $\$15{,}000$ |
| **Own Datacenter Annual Total (Fixed)** | **$\$45{,}000$** | **$\$45{,}000$** |
| **Public Cloud Variable Total ($\times \$0.20$/h)** | **$\$9{,}360$** *(79% Cheaper)* | **$\$52{,}560$** *(More Expensive)* |

> [!important] Load Shape Invariant
> Pay-per-use cloud pricing dominates **peaky, irregular, or uncertain workloads** because you never purchase permanent capacity for short spikes. Conversely, **flat, steady, 24/7 predictable workloads** running near continuous saturation can favor owned hardware or colocation once TCO assumptions (staff skills, egress, support, software licenses) are fully audited.

---

# 2. Cloud Billing Meters & Pricing Models

A monthly cloud invoice sums continuous telemetry measured across four core resource dimensions:
1. **Virtual Server Usage:** Compute hours/seconds scaled by instance vCPU/RAM tier (e.g., extra checkout web servers during holiday flash sales).
2. **Storage Usage:** Persistent gigabyte-months occupied by block volumes, database snapshots, or object buckets (e.g., product catalog media archives).
3. **Network Usage:** Data transfer / bandwidth charges—particularly **data egress** (e.g., millions of shoppers downloading product photography across the public internet).
4. **Cloud Service Usage:** API invocations, active SaaS seats, or managed queries (e.g., managed RDS or serverless function executions).

## 2.1 Comparing On-Demand, Committed, Spot & Serverless Pricing

| Pricing Model | Billing Mechanism | Unit Cost Profile | Operational Trade-Off | Optimal Enterprise Fit |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | Strictly billed per second/hour active; stop anytime | Highest unit rate | Zero lock-in; instant capacity risk if region constrained | Unpredictable spikes and temporary elasticity layers above steady base |
| **Committed / Reserved** | Binding 1- or 3-year commit to baseline usage | Substantial discount | You still pay **even if usage drops below commit** | Predictable, guaranteed steady-state baseline capacity |
| **Spot / Preemptible** | Bid on cloud provider's spare idle datacenter pool | Deepest discount (up to 90%) | Provider can reclaim capacity with minimal warning | Interruptible stateless batch analytics, rendering—*never* live checkout! |
| **Serverless (FaaS)** | Pay strictly per invocation + memory $\times$ runtime | $\$0.00$ while idle | Cold starts & max execution timeouts | Event-driven tasks (image thumbnails, webhooks, scheduled ETL) |

## 2.2 Pay-Per-Execution (Serverless) Economics & Breakeven Math
- **Mental Analogy:** A Virtual Machine is a **rented car** (you pay every hour it sits parked in a lot); a Serverless Function (e.g., AWS Lambda) is a **taxi ride** (you pay strictly for the distance and duration of each journey, paying nothing when parked).
- **AWS Lambda Billing Anatomy (US East x86 HTTP API Rates):**
  1. **Request Charge:** $\$0.20$ per $1\text{ million}$ function calls.
  2. **Compute Duration Charge:** Billed in **GB-seconds** ($\text{Memory GB} \times \text{Execution Seconds}$) at $\$0.0000166667/\text{GB-s}$ (note: increasing allocated memory proportionally grants faster CPU—$1{,}769\text{ MB}$ yields $1$ full vCPU).
  3. **API Gateway Overhead:** Public HTTP triggers add $\$1.00$ per $1\text{ million}$ HTTP requests.
- **Worked Breakeven Simulation (Product Photo Resizer):** Resizing one uploaded image consumes $0.5\text{ GB} \times 0.4\text{ s} = 0.2\text{ GB-s}$ on Lambda versus running one dedicated `$0.05/h` VM continuously ($730\text{ h} = \$36.50/\text{month}$ fixed):
  - *100,000 photos/month:* VM costs **$\$36.50$** vs. Function **$\$0.35$** (Function wins cleanly).
  - *10,000,000 photos/month:* VM costs **$\$36.50$** vs. Function **$\$35.40$** (Break-even sits at $\approx 10.3\text{ million}$ runs/month).
  - *15,000,000 photos/month:* VM costs **$\$36.50$** vs. Function **$\$53.10$** (Continuous VM becomes cheaper!).

> [!tip] Five Questions Every Analyst Must Ask a Cloud Price List
> Before locking an architectural cost estimate, convert these five provider terms into explicit spreadsheet assumptions: (1) What exact **unit** is metered? (2) Are there **minimum charges or commitments**? (3) How are **inbound vs. outbound data transfers** priced? (4) What is bundled inside **Support Plans**? (5) How does cost curve scale if workload grows **10x**?

---

# 3. Industry Case Studies: Obama Campaign vs. 37signals

| Case Study Dimension | **2012 Obama Campaign (Cloud Victory)** | **37signals Basecamp & HEY (Cloud Exit)** |
| :--- | :--- | :--- |
| **Workload Profile** | Six-month hard shelf-life culminating in a massive Election Day fundraising peak ($>\$1\text{B}$ processed). | Mature SaaS business exhibiting steady, highly predictable year-over-year baseline growth. |
| **Architectural Pressure** | Zero lead time to buy physical servers; impossible to justify CapEx for a multi-day final traffic spike. | Paying recurring cloud hourly premiums ($3.2\text{M}$ in 2022) for elasticity they rarely utilized. |
| **Strategic Action** | Deployed $200+$ cloud applications across public IaaS, PaaS, and SaaS under $\$500\text{k}$ cloud spend. | Purchased $\sim\$700\text{k}$ in Dell hardware placed inside two leased colocation cages (finishing June 2023). |
| **Financial Outcome** | Completely avoided stranded CapEx capacity; instantly turned off servers after November. | Lowered annual cloud footprint toward $\$1.3\text{M}$ (remaining storage), targeting $\sim\$2\text{M/yr}$ net savings. |

---

# 4. Cloud FinOps: Accountability, Tagging & Unit Economics

Gregor Hohpe (*Cloud Strategy*) warns that **"There ain't no such thing as a free lunch—not even in the cloud."** Self-service cloud consoles trigger the **Supermarket Effect**: engineers effortlessly spin up oversized VMs and orphaned storage volumes like tossing snacks into a shopping cart, exploding corporate **"Run" budgets** with no clear owner (*"The Surprising Month-3 Bill"*).

![[cloud_finops_framework_and_unit_economics.png]]

## 4.1 FinOps Cultural Practice & The Six Principles
**FinOps** (*Cloud Financial Management*) unites **Engineering** (who decide what runs), **Finance** (who track costs and accruals), and **Business/Product** (who understand customer value) into continuous near-real-time accountability:
1. **Teams Collaborate:** Cross-functional alignment across finance, tech, product, and business.
2. **Business Value Drives Decisions:** Optimize via unit economics—weighing cost alongside quality and delivery speed.
3. **Everyone Owns Their Usage:** Developers bake cost awareness directly into early system design.
4. **Data Is Timely & Accessible:** Surface granular real-time spend telemetry directly to engineers.
5. **Central Team Enables Best Practices:** A dedicated FinOps practice establishes guardrails while execution accountability stays distributed.
6. **Leverage Variable Cost as Opportunity:** Treat elasticity as a strategic lever to maximize business value rather than simply cutting spend blindly.

## 4.2 The Two Optimization Levers, Mandatory Tags & Unit Economics
Every cloud bill decomposes into two operational optimization knobs:

$$\text{Monthly Bill} = \text{Usage (Quantity)} \times \text{Rate (Price per Unit)}$$

- **Lever 1 — Usage Optimization (*Use Less*):** Shut down idle non-production test environments overnight, right-size over-provisioned VMs, and delete unattached storage disks.
- **Lever 2 — Rate Optimization (*Pay Less per Unit*):** Commit steady baseline demand to 1- or 3-year Reserved Instances / Savings Plans while keeping elastic peaks On-Demand.
- **Resource Tagging & Showback/Chargeback:** *"Untagged resources are costs nobody can explain."* Enforcing metadata tags (`team=web`, `env=prod`, `cost_center=checkout`) allows Finance to attribute every cent cleanly via **Showback** (visibility dashboards) or **Chargeback** (direct department billing) paired with threshold budget alerts.
- **Unit Economics (Cost per Business Unit):** Measuring total spend in isolation punishes business growth! Evaluate spend normalized by business output (e.g., cost per retail order):
  - *Month 1:* $\$1{,}190$ bill serving $20{,}000$ orders $\implies \mathbf{\$0.060 / \text{order}}$
  - *Month 2:* $\$1{,}560$ bill ($+31\%$) serving $30{,}000$ orders $\implies \mathbf{\$0.052 / \text{order}}$ (**$13\%$ lower unit cost** — proving infrastructure scaled super-efficiently!).

```hcl
# FINOPS GUARDRAIL IN INFRASTRUCTURE-AS-CODE (Terraform Mandatory Cost Tags)
resource "aws_instance" "checkout_worker" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.medium"

  # Mandatory FinOps Allocation Tags eliminating "untagged cost orphans"
  tags = {
    Name        = "retailer-checkout-worker"
    team        = "web-platform"
    environment = "production"
    product     = "web-shop"
    cost_center = "CC-402"
  }
}
```

---

# Lecture Notes
![[IS2212 - 05. Money, Costs, Pricing and FinOps.pdf]]
