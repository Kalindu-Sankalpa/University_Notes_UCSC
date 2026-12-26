This topic note covers evaluating and selecting enterprise IS solutions (`LO 2`), securing information in transit and at rest (`LO 3`), managing enterprise information asset risks via ISO 31000, quantitative ALE modeling, heat maps, and TARA (`LO 4`), and fulfilling statutory privacy obligations under Sri Lanka's Personal Data Protection Act (PDPA No. 9 of 2022, amended 2025) and the EU GDPR.

---

# 1. Evaluating & Selecting IS Solutions (`LO 2`)

Because enterprise IS selections lock in operational capabilities for a decade or more, poor selection causes misaligned software, budget overruns, and failed adoption. Criteria must be locked **before** vendor demonstrations so slick sales pitches do not bias objective scoring.

## 1.1 Five Criterion Categories & ISO/IEC 25010 Quality Checklist

- **Evaluation Domains:** **Strategic** (alignment, scalability), **Organisational** (cultural/process fit, training burden), **Technical** (security, API compatibility), **Economic** (acquisition + multi-year maintenance), and **Vendor** (financial stability, product maturity, local Sri Lankan support).
- **ISO/IEC 25010 Non-Functional Quality Checklist:** Functional suitability, Performance efficiency, Compatibility, Usability, Reliability, Security, Maintainability, and Portability *(updated in 2023 to also emphasize interaction capability and safety)*.

## 1.2 Weighted Scoring Model & Economic Metrics

$$\text{Weighted Score} = \frac{\sum_{i=1}^{k} (\text{Weight}_i \times \text{Score}_i)}{100}, \quad \text{where } \sum \text{Weight}_i = 100$$

| Criterion | Weight ($\%$) | Vendor A | Vendor B | Vendor C |
| :--- | :---: | :---: | :---: | :---: |
| **Functional Fit** | $30$ | $4$ | $3$ | $5$ |
| **Total Cost of Ownership (TCO)** | $20$ | $3$ | $5$ | $2$ |
| **Local Vendor Support** | $15$ | $4$ | $3$ | $4$ |
| **Integration / Technical** | $15$ | $3$ | $4$ | $4$ |
| **Usability** | $10$ | $4$ | $3$ | $4$ |
| **Security** | $10$ | $4$ | $3$ | $5$ |
| **Weighted Score (out of 5)** | **$100$** | **$3.65$** | **$3.55$** | **$4.00$** |

- **Sensitivity Testing:** Vendor C wins ($4.00$) despite the weakest TCO score ($2$) because Functional Fit carries $30\%$ weight; analysts must test whether raising TCO weight to $35\%$ flips the ranking.
- **Financial Evaluation Formulas:**
  - **TCO (Total Cost of Ownership):** Purchase + implementation + licenses + support + training + upgrades over the full lifecycle.
  - **ROI:** $\frac{\text{Total Benefits} - \text{Total Costs}}{\text{Total Costs}} \times 100\%$
  - **Payback Period:** Elapsed time until cumulative benefits equal cumulative costs.
  - **NPV (Net Present Value):** Present value of discounted future net cash flows minus initial investment ($> 0$ creates value).

## 1.3 Business Case, Structured Selection & Sourcing Trade-Offs

- **Mandatory Business Case Components:** Executive Summary, Problem/Opportunity, Strategic Alignment, Options Analysis (**always including *"Do Nothing"* as a baseline**), Cost–Benefit Analysis (tangible + intangible), Risk Assessment, Implementation Plan, and Success KPIs.
- **Structured Selection Pipeline:** `Requirements` $\rightarrow$ `RFI` (market scan, long list) $\rightarrow$ `RFP` (formal comparable bids prioritized as *Must / Should / Could*, commercial SLAs, and **data exit terms**) $\rightarrow$ `Scripted Demos` (testing *your* real scenarios, e.g., partial order returns) $\rightarrow$ `Proof of Concept (PoC)` (validating with real data) $\rightarrow$ `Negotiate Contract`.

| Sourcing Option | Strategic Pros | Strategic Cons & Risks |
| :--- | :--- | :--- |
| **Buy Packaged (COTS)** | Proven reliability, faster rollout, embedded best practices. | Imperfect workflow fit; customisation is costly. |
| **SaaS / Cloud** | Low upfront CapEx, rapid start, vendor-managed patches. | Less control, data residency constraints, vendor lock-in. |
| **Build Bespoke** | Exact fit; can establish a unique competitive differentiator. | Slowest, highest cost/risk, heavy ongoing maintenance burden. |
| **Customise Package** | Closer alignment than vanilla software. | Escalates implementation risk and breaks seamless future upgrades. |

---

# 2. Information Security & Securing Transmissions (`LO 3`)

Information security is a **board-level business risk owned by management and delivered with IT**. Breaches cause direct revenue loss, regulatory penalties, and reputational collapse.

![IS Evaluation, Security Defence-in-Depth, Risk Heat Map & TARA Matrix](Images/is_security_risk_and_tara.png)

## 2.1 The CIA Triad & Threat Landscape

- **Confidentiality:** Ensuring information is accessible only to authorized identities (e.g., preventing leaked hospital patient records) via encryption and access controls.
- **Integrity:** Guaranteeing data remains accurate and untampered (e.g., preventing unauthorized bank-balance edits) via cryptographic hashing (`SHA-256`), digital signatures, and immutable audit logs.
- **Availability:** Ensuring systems and data remain operational when required (e.g., preventing payment gateway collapse on salary day) via backups, redundancy, and DDoS mitigation. *(Extended in modern governance with **authenticity**, **accountability**, and **non-repudiation**).*
- **Primary Threats:** Malware & ransomware extortion, phishing / social engineering (targeting people rather than technology), malicious or negligent insiders, Denial of Service (DoS), cloud data misconfiguration/leakage, and third-party vendor supply-chain compromises.

## 2.2 Securing Information in Transit & Cryptographic Building Blocks

| Transmission Channel | Mandatory Security Techniques |
| :--- | :--- |
| **Web & Mobile Apps** | **TLS (HTTPS)** transport encryption and strict X.509 certificate validation. |
| **Remote Access / Branches** | **VPN (IPsec / TLS tunnels)** paired with network micro-segmentation. |
| **APIs & Web Services** | **TLS** + **OAuth 2.0** bearer tokens, scoped API keys, rate limiting, and API gateways. |
| **Corporate Email** | Server-to-server TLS, **S/MIME or PGP** end-to-end encryption, plus **SPF, DKIM, and DMARC** anti-spoofing. |
| **Batch File Transfer** | **SFTP / FTPS** (never plaintext FTP) with payload-level file encryption. |
| **Documents & Transactions** | **Digital signatures** and **PKI certificates** verifying signer authenticity and integrity. |

- **Symmetric vs. Asymmetric Encryption & Hashing:** **Symmetric** (`AES`) uses one fast shared secret key for bulk encryption (key-distribution challenge); **Asymmetric** (`RSA`, `ECC`) uses a public/private key pair for secure key exchange and digital signatures; **Hashing** (`SHA-256`) computes a one-way, irreversible fixed fingerprint for integrity checks and password verification. *(HTTPS combines both: asymmetric handshake to negotiate a symmetric session key).*

## 2.3 Controls Matrix, Defence in Depth, IAM & Standards

| Control Type | Preventive (Stop Before) | Detective (Spot During/After) | Corrective (Recover After) |
| :--- | :--- | :--- | :--- |
| **Administrative** | Security policies, awareness training, vetting. | Security audits, periodic access reviews. | Incident response & crisis playbooks. |
| **Technical** | Encryption, **MFA**, firewalls, RBAC. | Intrusion detection (IDS), **SIEM** log monitoring. | Restoring immutable backups, emergency patching. |
| **Physical** | Biometric locks, ID badges, secure server rooms. | CCTV surveillance, motion alarms. | Fire suppression, disaster recovery alternate site. |

- **7-Layer Defence in Depth:** Policies & People $\rightarrow$ Physical $\rightarrow$ Perimeter $\rightarrow$ Network $\rightarrow$ Endpoint $\rightarrow$ Application $\rightarrow$ Data (ensuring a single breached control does not expose core assets).
- **Identity & Access Management (IAM):** **Identification** (unique user IDs, no shared logins) $\rightarrow$ **Authentication** (passwords + mandatory **MFA**) $\rightarrow$ **Authorisation** (Least Privilege via **RBAC**) $\rightarrow$ **Accountability** (audit logs and access reviews).
- **Frameworks:** **ISO/IEC 27001** (certifiable ISMS), **NIST CSF 2.0** (*Govern, Identify, Protect, Detect, Respond, Recover* — adding *Govern* in 2024 for board accountability), **CIS Controls**, plus **CBSL Technology Risk Directions** and **Sri Lanka CERT**.

---

# 3. Risk Management for Information Assets (`LO 4`)

$$\text{Risk} = \text{Likelihood} \times \text{Impact}$$

Risk emerges only where a **Threat** can exploit a **Vulnerability** in a valuable **Asset**. Organizations distinguish **Inherent Risk** (baseline before controls) from **Residual Risk** (remaining after controls) against executive **Risk Appetite**.

## 3.1 ISO 31000:2018 Process & Risk Identification

- **ISO 31000 Flow:** Continuous *Communication & Consultation* and *Monitoring & Review* run parallel to: `Scope, Context & Criteria` $\rightarrow$ **Risk Assessment** (`Identify` $\rightarrow$ `Analyse` $\rightarrow$ `Evaluate/Prioritise`) $\rightarrow$ `Risk Treatment` $\rightarrow$ `Recording & Reporting`.
- **Identification Techniques:** Asset & CIA valuation inventories, **STRIDE Threat Modeling** (*Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege*), cross-functional workshops, ISO 27001/CIS checklists, and technical vulnerability scans / penetration tests.

## 3.2 Qualitative Heat Maps vs. Quantitative ALE Modeling

- **Qualitative Analysis:** Scores Likelihood ($1\text{--}5$) and Impact ($1\text{--}5$) on a $5\times 5$ Heat Map (Red = immediate treatment, Amber = planned treatment, Green = accept & monitor). Fast and intuitive, though subjective.
- **Quantitative Analysis (Cost–Benefit Justification):**
  $$\text{SLE} = \text{Asset Value} \times \text{Exposure Factor (EF)}, \qquad \text{ALE} = \text{SLE} \times \text{ARO}$$
  *Worked Example:* A customer database is valued at $\text{LKR } 20,000,000$ with $\text{EF} = 40\%$ ($\text{SLE} = \text{LKR } 8,000,000$) and $\text{ARO} = 0.25$ (once every 4 years), yielding baseline $\text{ALE} = \text{LKR } 2,000,000/\text{yr}$. Deploying a security control costing $\text{LKR } 750,000/\text{yr}$ drops $\text{ARO}$ to $0.05$ ($\text{new ALE} = \text{LKR } 400,000/\text{yr}$), saving $\text{LKR } 1,600,000/\text{yr}$ for a **net annual benefit of $\text{LKR } 850,000/\text{yr}$**.

## 3.3 TARA Risk Treatment Options & Hospital Cloud HIS Case

| TARA Strategy | Risk Profile (Likelihood / Impact) | Core Mechanism & Caveat |
| :--- | :--- | :--- |
| **Reduce (Mitigate)** | High Likelihood, Lower Impact | Deploy preventive/detective controls (MFA, immutable backups, EDR, training). |
| **Avoid** | High Likelihood, High Impact | Halt or redesign the risky activity (cancel launch, change scope or vendor). |
| **Accept** | Low Likelihood, Low Impact | Formally acknowledge residual risk, monitor, and maintain contingency plans. |
| **Transfer (Share)** | Low Likelihood, High Impact | Cyber insurance, contractual SLAs, outsourcing *(transfers financial loss, **never reputational damage**)*. |

*Hospital Cloud HIS Risk Register (Colombo Hospital Migrating Patient & Billing Data Outside Sri Lanka):*
- **R1 (`L=4, I=5, Score=20`, Owner: CIO):** Ransomware encrypts HIS $\rightarrow$ **Reduce** via immutable offline backups, EDR, and automated patching.
- **R2 (`L=3, I=4, Score=12`, Owner: CISO):** Staff credentials phished $\rightarrow$ **Reduce** via mandatory MFA and phishing awareness drills.
- **R3 (`L=2, I=5, Score=10`, Owner: CIO):** Cloud provider outage $\rightarrow$ **Reduce / Transfer** via strict uptime SLAs and an offline clinical fallback protocol.
- **R4 (`L=4, I=2, Score=8`, Owner: Medical Director):** Staff misuse patient records $\rightarrow$ **Reduce** via strict RBAC, immutable access audit logs, and disciplinary policy.
- **R5 (`L=1, I=3, Score=3`, Owner: IT Ops):** Lost laptop (already full-disk encrypted) $\rightarrow$ **Accept** and monitor remote-wipe inventory.

---

# 4. Privacy Law Compliance: Sri Lanka PDPA & EU GDPR

Privacy compliance cannot be bolted on post-launch; **Privacy by Design** embeds five steps from initial RFP requirements: (1) Data inventory, (2) Lawful basis & privacy notices, (3) Impact assessment & data minimisation, (4) Encryption, processor contracts & cross-border safeguards, and (5) Rights-request handling, breach response & staff training.

| Regulatory Dimension | Sri Lanka PDPA (Act No. 9 of 2022, Amended 2025) | EU GDPR |
| :--- | :--- | :--- |
| **Enforcement Status** | Core compliance provisions (Part I & Part III) effective **1 January 2027**. | Enforced since **May 2018**. |
| **Supervisory Regulator** | Data Protection Authority (DPA) of Sri Lanka. | EU National Supervisory Authorities. |
| **Core Principles** | Lawfulness, purpose limitation, minimisation, accuracy, storage limits, integrity/confidentiality, transparency. | Equivalent core principles plus explicit **accountability**. |
| **Data Subject Rights** | Access, rectification, erasure, objection, withdraw consent, **review of automated decisions**. | Full rights including data portability and automated-decision safeguards. |
| **Controller Duties** | Appoint DPO, Data Protection Impact Assessments (DPIAs), breach notification, processor contracts, **cross-border transfer rules** (critical for health data—a special category). | DPO, DPIA, strict **72-hour breach notification**, adequacy/SCC transfer rules. |
| **Maximum Penalties** | Up to **LKR 10 million** per non-compliance (higher for repeat violations). | Up to **€20 million or $4\%$ of global annual turnover**. |

---

# Lecture Notes
![[IS2208 ISMS 07 Evaluating IS Solutions Security and Risk.pptx]]
