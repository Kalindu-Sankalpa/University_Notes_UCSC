This topic note covers **cloud-native building blocks** that turn disposable infrastructure into reproducible production systems—comparing **virtual servers, containers, and serverless (FaaS)**, detailing **immutable container images and Kubernetes orchestration**, analyzing **Infrastructure as Code (IaC)** and **idempotent configuration management**, and applying the **FROSST framework** to assess application cloud readiness.

---

# 1. The "It Works on My Laptop" Problem & Compute Continuum

In Lecture 6 ([[Cloud Architecture & Resilience]]), we established that cloud-native servers come and go dynamically. Yet if a developer builds a new web shop recommendation feature that works on her laptop, waits three weeks for a test environment where it breaks due to mismatched library versions, and then fails differently in production, elastic scaling collapses. **Three execution models** solve deployment and environment isolation at different abstraction layers:

![[compute_continuum_and_container_lifecycle.png]]

| Dimension | Virtual Server (VM) | Container | Serverless (FaaS) |
| :--- | :--- | :--- | :--- |
| **Abstraction Boundary** | Complete guest OS + virtualized hardware via **hypervisor** | App + libraries/runtime sharing the **host OS kernel** via container engine | Function code + provider-managed runtime on invisible server pools |
| **Startup Latency** | $5\text{–}10\text{ minutes}$ | Usually **under $1\text{ minute}$** (seconds) | Milliseconds to seconds (per-event invocation) |
| **Isolation Strength** | **Strongest** ("thick walls": separate OS kernels) | **Lightweight** ("thin walls": shared host kernel, isolated filesystem & ports) | Provider-enforced sandbox per function invocation |
| **Operational Burden** | You harden OS images, patch packages, and manage scaling | You package immutable images and manage the host cluster size/scaling | **Zero server management** ("Server-worry-less"); provider scales automatically |
| **Billing Model** | Per VM-hour regardless of idle CPU | Per host VM/cluster capacity | **Precise per-execution billing** (scales to zero when idle) |

> [!important] Not a Mandatory Maturity Ladder
> Cloud strategies often draw a linear progression from Virtual Servers $\rightarrow$ Containers $\rightarrow$ Serverless. Resist this fallacy: **serverless is not universally superior to containers, nor are containers always better than VMs**. Match each workload to the compute model whose cost, latency, isolation, and state profile fits best—and beware **resume-driven architecture** (adopting Kubernetes simply because *"it looks good on a CV"*).

---

# 2. Containers, Immutability & Orchestration

Like a standardized **shipping container** (*enclosed/sealed*, *uniform exterior*, *tightly stacked*, *loaded before the ship arrives*), a software container bundles an application with its exact runtime dependencies so one toolchain handles every workload predictably. **Where the analogy breaks:** a shipping container lost overboard is gone forever, whereas a failed software container **re-spawns automatically in seconds**.

## 2.1 Anatomy of a Container Build & Core Vocabulary
A container spans build, deployment, and runtime through three mechanisms: **(1) Packaging** everything in a `Dockerfile`, **(2) Inheritance** from a base image so you only add your application layer, and **(3) Lightweight isolation** of filesystems and network ports over a shared OS.

```dockerfile
# CONTAINER BUILD FILE (Dockerfile): Every instruction creates a cached, immutable layer
FROM python:3.12-slim                  # Base image inheritance (Python runtime included)
COPY shop/ /app                        # Copy application source into container filesystem
RUN pip install -r /app/req.txt        # Install exact pinned dependencies once at build time
CMD ["python", "/app/main.py"]         # Default entrypoint executed on container startup
```

- **Container Image:** Read-only, layered template built from a `Dockerfile` containing app code, runtime, and libraries.
- **Container Engine:** Daemon (e.g., Docker, containerd) that instantiates and runs isolated containers from images on a host OS.
- **Host & Host Cluster:** A physical or virtual server running containers; multiple hosts grouped into a **cluster** for capacity, load balancing, and availability.
- **Registry:** Central artifact store (e.g., Docker Hub, Amazon ECR, private registry) from which hosts pull signed images.

> [!warning] The Immutability Invariant
> **Never SSH into or patch a running container in place.** Once built, a container image is **immutable**. To apply a security patch or bug fix, edit the `Dockerfile`, rebuild a new tagged image, push it to the registry, and replace old containers cleanly.

## 2.2 Benefits, Risks & When NOT to Containerize
- **Key Benefits:** Small resource footprint, rapid scale-out, automatic replacement of failed instances, fast CI/CD integration, version tracking/rollbacks, and portability across cloud or on-premises hosts.
- **Risks & Security Exposure ("Thin Walls & Border Control"):** Because containers share the **host OS kernel**, a kernel exploit or host compromise affects *every* container on that machine (an attack route hypervisors block). Furthermore, an image inheriting from a compromised public base image inherits its malware—mandating **image vulnerability scanning** and a **private registry of trusted images**.
- **When NOT to Use Containers:**
  - **Massive Monoliths:** If the app itself dwarfs the OS footprint, container savings are negligible; automate deployment with Ansible/Chef/Puppet instead.
  - **I/O-Heavy / Performance-Critical Apps:** Workloads sensitive to storage/network virtualization overhead.
  - **Relational Databases:** Mature databases have native multi-user isolation and prefer dedicated persistence rather than ephemeral container layers.
  - **High-Security Multi-Tenancy:** Workloads requiring strict hypervisor-level kernel separation.

## 2.3 Container Orchestration (Kubernetes)
Managing dozens or thousands of containers across a host cluster requires an **orchestrator** (most prominently **Kubernetes**). The operator workflow follows four steps: **(1)** build image $\rightarrow$ **(2)** push to registry $\rightarrow$ **(3)** declare desired state (replica count, network, storage) $\rightarrow$ **(4)** the orchestrator continuously reconciles reality by:
- **Scheduling** containers onto healthy hosts with spare capacity.
- **Load Balancing & Service Discovery** so dynamic containers locate each other cleanly.
- **Auto-Scaling** replica counts up/down with live demand.
- **Self-Healing & Rolling Updates:** Restarting crashed containers and rolling out new versions **with zero downtime**.

---

# 3. Serverless Computing ("Server-Worry-Less" / FaaS)

**Serverless** does *not* eliminate servers—the code still runs on physical servers, VMs, or containers—but the cloud provider completely abstracts capacity planning, OS patching, resilience, and elasticity. Under **Function as a Service (FaaS)** (e.g., AWS Lambda), developers upload discrete functions and event triggers, paying strictly for active execution milliseconds.

## 3.1 FaaS Characteristics & Event-Driven Web Shop
- **Application Traits:** **Stateless** (zero local persistence between runs; state lives externally in DB/object storage), **Self-contained** (code + dependencies zipped together), **Event-triggered** (HTTP request, queue message, file upload, cron timer), and **Ephemeral** (executes one job and terminates).
- **Platform Traits:** Auto-scales seamlessly, **scales to zero** (no idle compute bill), enables simple deployment, and unlocks **transaction-level economics** (comparing exact compute cost per execution against business value).
- **Event-Driven Web Shop Pipeline:**
  - `Photo Uploaded` $\longrightarrow$ `make_thumbnails()` $\longrightarrow$ writes resized assets to Object Storage.
  - `Order Placed` $\longrightarrow$ `send_confirmation()` $\longrightarrow$ reads Order DB & dispatches email.
  - `Every Night, 2:00 AM` $\longrightarrow$ `sales_report()` $\longrightarrow$ aggregates daily revenue from DB.
- **Trade-Offs to Weigh:** Language/library runtime restrictions and execution timeouts, **vendor lock-in** from deep integration with provider IAM/monitoring, mandatory externalization of all state, and **"zero traffic $\neq$ zero cost"** (stored data in S3/RDS still incurs monthly storage fees).

## 3.2 Worked Exercise: Retailer Compute Placement Matrix

| Retailer Workload | Optimal Compute Model | Architectural Rationale |
| :--- | :--- | :--- |
| **Web Shop Front End** | **Containers or Virtual Servers** | Continuously busy throughout the day, so per-execution FaaS billing can exceed container/VM cost; scales out smoothly for flash sales. |
| **Product Photo Resizing** | **Serverless (FaaS)** | Short, event-triggered bursts upon upload; sits idle most of the day so scale-to-zero saves money. |
| **Legacy Vendor Stock App** | **Virtual Server (VM)** | Monolithic third-party binary built for one large server that cannot be refactored. |
| **Nightly Sales Report** | **Serverless or Timed Container** | Runs once daily at 2:00 AM within execution limits; zero reason to pay for a 24/7 idle server. |
| **Main Orders Database** | **Managed DB or Virtual Server** | Requires persistent, non-disposable durable storage and native DB concurrency controls. |

---

# 4. Infrastructure as Code (IaC), Disposability & SRE

> **Case Study — Australian Telecom ($200\text{M}$ Data Warehouse, 2009):** Ten parallel work streams fell behind schedule waiting up to **8 weeks** for test environments. Only **$50\%$** of dev/test code matched production because operators applied manual ad-hoc fixes without committing them. By placing all environment definitions into version control and automating provisioning, **environment delivery dropped from 8 weeks to 1 day**.

![[iac_disposability_and_frosst.png]]

## 4.1 GitOps, Declarative Idempotency & Tool Taxonomy
Because cloud infrastructure is exposed via APIs, entire environments can be defined in version-controlled text files (**GitOps**): **Infrastructure Creation** (Terraform/Pulumi/CloudFormation templates, VM images, firewall/network/DNS rules) + **Software Configuration** (Ansible/Puppet/Chef/Salt recipes, Dockerfiles, DB schema migrations). *(Note: Multi-cloud IaC tools lower switching friction, but provider-specific options still "leak" through and bind you to the tool itself).*

```yaml
# IMPERATIVE (Fragile: assumes clean slate)     | # DECLARATIVE (Idempotent: converges to target state)
#   apt install -y nginx                        | - name: Ensure NGINX web server is installed
#   useradd shop     # Fails on 2nd run!        |   apt: { name: nginx, state: present }
#   echo "..." >> /etc/hosts  # Duplicates!     | - name: Ensure shop user exists
                                                |   user: { name: shop, state: present }
                                                | - name: Ensure NGINX service is running
                                                |   service: { name: nginx, state: started }
```

- **Idempotency Invariant:** Applying a declarative IaC script $N$ times produces the **exact same end state** as applying it once—making it safe to re-run continuously to heal configuration drift.

| Dimension | Provisioning Tools | Configuration Management Tools |
| :--- | :--- | :--- |
| **Core Question** | *"Which infrastructure resources exist?"* | *"What software/config lives inside each server?"* |
| **Managed Scope** | Networks, VPCs, VMs, disks, load balancers, DNS, IAM | OS packages, config files, users, system services |
| **Control Plane** | Calls cloud provider APIs (AWS, Azure, OpenStack) | Connects to the OS (typically via SSH or local agent) |
| **State Tracking** | Maintains a **state file** mapping code to live cloud IDs | **Stateless**—inspects live OS state on every run |
| **Examples** | **Terraform**, **OpenTofu**, **AWS CloudFormation**, **Pulumi** | **Ansible**, **Puppet**, **Chef**, **Salt** |

## 4.2 Pets vs. Cattle, Disposability & SRE Error Budgets
- **Pets vs. Cattle (Bill Baker, Microsoft):** Traditional servers were treated like **pets**—given unique names and nursed back to health via manual SSH fixes when sick (leaving undocumented snowflakes nobody can rebuild after a disaster). Cloud servers are **cattle**—numbered, identical, and **replaced rather than repaired** whenever broken.
- **Immutable Infrastructure:** Teams disable SSH logins to production altogether; every change enters Git and triggers a clean rebuild.
- **Disposability (The New "-ility"):** *"Servers aren't assets, they're a liability."* Disposability yields **Consistency** (manual hacks and malware cannot survive a rebuild), **Transparency** (read the Git script rather than scanning live servers), and **Less Stress** (a dead node is routine, never a crisis).
- **Seven Values of Automation & SRE:** Automation delivers **(1) Speed**, **(2) Repeatability** (eliminating human typos), **(3) Confidence**, **(4) Resilience** (redeploying in minutes), **(5) Transparency**, **(6) Lower Machine Cost** (safely exploiting cheap, reclaimable **Spot Instances**), and **(7) Compliance**. **Site Reliability Engineering (SRE)** applies software engineering to cloud operations—automating toil and balancing release velocity against uptime using an explicit **Error Budget**.

---

# 5. Cloud-Readiness Audit: The `FROSST` Framework

To prevent teams from deploying brittle monoliths onto cloud platforms and blaming the cloud when they fail, Jean-François Landreau introduced **FROSST**—six reinforcing characteristics of applications that are *"good friends with the cloud"* (scored $1\text{ [poor]}$ to $3\text{ [good]}$):

| FROSST Pillar | Core Principle | Lifted Web Shop Score | Concrete Cloud-Native Remediation |
| :--- | :--- | :---: | :--- |
| **F — Frugal** | Minimal CPU/RAM footprint ($128\text{ MB}$ vs $512\text{ MB}$ matters at $1{,}000\times$ scale) & fast boot. | **1–2** | Replace peak-sized VMs with smaller containers/nodes that auto-scale with traffic. |
| **R — Relocatable** | Expects sudden eviction (spot preemption, AZ failover, scale-in); **externalizes all state**. | **1** | Move shopping carts out of local server RAM into a shared store (Redis / DynamoDB). |
| **O — Observable** | Diagnosable without a debugger via `/healthz` liveness/readiness probes, metrics & logs. | **1–2** | Expose load-balancer health endpoints and stream logs/metrics to central observability. |
| **S — Seamlessly Updatable** | Zero nighttime/weekend downtime; backward-compatible APIs, rolling updates & **feature toggles**. | **1** | Run two versions side by side during zero-downtime rolling deployments. |
| **S — Internally Secured** | Zero-trust ("never rely solely on the perimeter firewall"); authenticate callers & validate inputs. | **?** | Enforce per-service auth/authz and continuously test against the **OWASP Top Ten**. |
| **T — Failure Tolerant** | Expect downstream dependencies to break and **degrade gracefully**. | **1** | Replicate DB across Multi-AZ; if personalized recommendations fail, show popular items and keep taking orders! |

> [!tip] Closing the Loop on "It Works on My Laptop"
> **(1) Mismatched library versions** $\longrightarrow$ solved by an **immutable container image** built once and run everywhere. **(2) Three-week test environment delays** $\longrightarrow$ solved by **version-controlled IaC**. **(3) Unreproducible production bugs** $\longrightarrow$ solved by **observable services** and **disposable servers rebuilt from code**.

---

# Lecture Notes
![[IS2212 - 07. Cloud-Native Building Blocks.pdf]]
