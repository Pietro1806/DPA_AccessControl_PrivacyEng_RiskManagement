# Access Control, Privacy Engineering & Risk Management for an AML/CFT Provider (Case Study)

Academic case study developed for the course **Data Protection, Privacy and Anonymity** (Politecnico di Torino, A.Y. 2025/2026).  
The work explores how an **Anti-Money Laundering / Counter-Terrorism Financing (AML/CFT) provider** can design a secure and privacy-conscious platform by combining **Zero Trust Architecture**, **fine-grained access control**, **privacy engineering**, and **risk management**.

**Authors:** Pietro Vernuccio, Pierfrancesco Vicari  

---

## Project Goals

AML/CFT platforms process **highly sensitive financial intelligence and PII**, creating a structural tension between:
- large-scale monitoring / investigations,
- protection of individuals’ rights and privacy,
- strong security and compliance requirements.
---

## Part 1 — Security Architecture

### 1) Zero Trust Architecture (ZTA)
Based on **NIST SP 800-207**, the architecture follows “**never trust, always verify**”, treating the enterprise network (LAN, VPN, remote) as **untrusted by default** and enforcing **per-session** access decisions using real-time context (identity, device posture, telemetry, threat intel). 

Key concepts addressed:
- LAN as untrusted environment
- BYOD / unmanaged devices / third-party access handled with conditional access and segmentation
- ZTA logical components: **PEP / PDP (Policy Engine + Policy Admin) / CDM**
- Trust Algorithm for continuous authorization and session revocation

### 2) Access Control & Digital Identity
The access control strategy emphasizes:
- **Least Privilege**
- **Separation of Duties (SoD)** (e.g., SAR workflows)
- **Session management & step-up authentication**
- **Information flow enforcement** to reduce leakage risks 

Digital identity is designed using **NIST SP 800-63-3**:
- **IAL / AAL / FAL**
- identity proofing & enrollment lifecycle (issuance, binding, recovery, revocation)

### 3) ABAC as the Authorization Model
To support ZTA’s contextual, dynamic decisions, the case study adopts **Attribute-Based Access Control (ABAC)** (NIST SP 800-162).  
ABAC enables granular policies using subject/object/context attributes (e.g., jurisdiction, transaction amount, device type, network zone), avoiding RBAC role explosion and enabling millisecond evaluation.

---

## Part 2 — Privacy Engineering & Compliance

### 4) Audit & Accountability
The platform relies on **tamper-proof audit logs** for:
- compliance evidence (who accessed what, when, where, under which conditions),
- GDPR accountability for PII access,
- forensic investigations after incidents.

Logs are protected and stored using **WORM (Write Once Read Many)** mechanisms to support non-repudiation.

### 5) Privacy Principles & Privacy by Design/Default
The privacy layer is grounded in:
- **FIPPs** (Transparency, Data Minimization, Use Limitation, Accountability, etc.) 
- **NIST Privacy Engineering** + **NIST Privacy Framework Core functions** (Identify-P, Govern-P, Control-P, Communicate-P, Protect-P)

Privacy is then embedded through **Privacy by Design & by Default**, including Cavoukian’s principles and a concrete mapping to ZTA (e.g., proactive controls via CDM + trust algorithm; least privilege and default data masking for sensitive fields).

### 6) Data Lifecycle & De-identification
The case study addresses controls across the full **data lifecycle** (collect → store → process → share → archive → delete) and discusses de-identification techniques:
- **pseudonymization / tokenization**
- **data masking**
- **k-anonymity / generalization**
balancing privacy risk vs utility.

---

## Risk Management

### 7) RMF + Risk Assessment
A multi-tier risk management strategy (business, security, privacy) is presented, clarifying **risk ownership** (e.g., CISO for cyber-risk, DPO for privacy risk).
The work leverages **NIST RMF (SP 800-37 Rev.2)** with its 7-step lifecycle (Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor).
### 8) PRAM + DPIA
To bridge engineering risk analysis with EU legal requirements:
- **NIST PRAM** is used to identify privacy risks via *problematic data actions*, assess likelihood/impact, prioritize and select controls (Define → Map → Assess → Treat). 
- **GDPR DPIA (Art. 35)** is included as the compliance instrument, highlighting required cases and the 4 mandatory components (processing description, necessity/proportionality, risks to rights & freedoms, mitigating measures). DPIA is treated as a **living process**.

---

## Break-Glass (Emergency Access)

The architecture includes a controlled **Break-Glass** mechanism for exceptional conditions (e.g., IdP outage, critical incident response).  
Controls include:
- credential vaulting via **PAM**,
- **dual control / two-person approval**,
- maximum alerting + non-repudiation,
- full session recording,
- time-bounded access + automatic credential rotation.

---


## References (Standards & Frameworks)

Main standards used in the report include:
- NIST SP 800-207 (Zero Trust Architecture)
- NIST SP 800-63-3 (Digital Identity Guidelines)
- NIST SP 800-162 (ABAC)
- NISTIR 8062 (Privacy Engineering & Risk Management)
- NIST Privacy Framework
- NIST SP 800-37 Rev.2 (RMF), NIST SP 800-30 (Risk Assessments)
- GDPR DPIA (Art. 35)

(Full bibliography available in the PDF.)

