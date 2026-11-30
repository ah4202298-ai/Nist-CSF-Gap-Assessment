# 02 — NIST CSF 2.0 Maturity Scoring Model

## 1. Purpose
This document establishes the standardized **0 to 4 Maturity Scoring Scale**, target maturity baselines, and gap prioritization logic used to evaluate **CHMart** across all six NIST Cybersecurity Framework (CSF) 2.0 functions (**Govern, Identify, Protect, Detect, Respond, Recover**).

---

## 2. Maturity Scoring Scale (0–4)
Each in-scope NIST CSF 2.0 subcategory is scored based on observable technical configurations, documented policies, and operational consistency:

| Score | Maturity Level | Operational Definition & Assessment Criteria |
| :---: | :--- | :--- |
| **0** | **Not Implemented** | No policy, standard, or technical control exists. The security practice is entirely absent across the environment. |
| **1** | **Ad Hoc** | Controls or activities are performed informally on a reactive, case-by-case basis with no written documentation, assigned ownership, or repeatability. |
| **2** | **Defined** | Policies, procedures, or technical controls are documented or partially deployed, but enforcement is inconsistent across systems, teams, or business units. |
| **3** | **Implemented and Consistently Followed** | Standardized policies and technical controls are fully deployed, consistently enforced across all in-scope systems, and actively maintained by designated owners. |
| **4** | **Measured and Continuously Improved** | Controls are automated where possible, continuously monitored via metrics/KPIs, regularly validated through audits or simulations (e.g., DR drills, tabletop exercises), and updated based on lessons learned. |

---

## 3. Target Maturity Profile for CHMart
CHMart establishes a **baseline Target Score of 3 (Implemented and Consistently Followed)** across most NIST CSF 2.0 subcategories, with selective adjustments based on business risk and operational reality:

| NIST CSF 2.0 Function | Target Score | Rationale for Target Selection |
| :--- | :---: | :--- |
| **Govern (GV)** | **3** | As a 120-person e-commerce business handling customer PII and financial transactions, CHMart requires formally approved security policies, clear role ownership, and structured vendor risk oversight—without the heavy compliance bureaucracy of a Tier-4 enterprise. |
| **Identify (ID)** | **3** | Accurate, consistently maintained asset inventories, data classification, and vulnerability tracking are essential prerequisites before technical protections can be enforced reliably. |
| **Protect (PR)** | **3** *(4 for IAM & Backups)* | Consistent enforcement of MFA, least privilege, encryption, and security awareness across all staff (Score 3) closes the majority of external attack vectors. High-impact controls like **Identity & Access Management (PR.AA)** and **Data Resilience/Backups (PR.DS)** target **Score 4** due to direct exposure of customer storefront accounts and order databases. |
| **Detect (DE)** | **3** | Centralized log ingestion, SIEM alerting, and endpoint monitoring must be consistently operational across servers and workstations to eliminate blind spots, while avoiding full 24/7 custom SOC engineering overhead (Score 4) at current company size. |
| **Respond (RS)** | **3** | A documented Incident Response Plan with defined escalation paths, containment playbooks, and communication templates is mandatory to minimize breach impact and regulatory exposure. |
| **Recover (RC)** | **3** | Documented recovery procedures combined with scheduled, tested backup restorations ensure CHMart can meet Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) during ransomware or outage events. |

### Why Target Score 3 (Instead of 4 Across All Controls)?
* **Proportional to Company Size & Budget:** Achieving Score 4 across every subcategory requires dedicated GRC automation tooling, full-time security engineering teams, and continuous internal audit cycles that exceed the resource capacity of a mid-sized (~120-employee) regional retailer.
* **Risk-Based Resource Allocation:** Moving critical gaps from **Score 0–1 to Score 3** eliminates ~80–90% of practical operational risk (such as unmonitored endpoints, password-only logins, and untested backups) at a fraction of the cost of Score 4 optimization.
* **Audit & Regulatory Readiness:** Score 3 satisfies foundational alignment with ISO/IEC 27001:2022 controls established in [Project 1](https://github.com/ah4202298-ai/ISO-27001-Risk-Assessment-GRC-) and demonstrates defensible due care to payment partners and regulators.

---

## 4. Gap Calculation & Prioritization Rules
For every evaluated NIST CSF 2.0 subcategory, the maturity gap is calculated as:

`Gap Score = Target Score - Current Score`

| Gap Score | Priority Level | Remediation Action Standard |
| :---: | :---: | :--- |
| **0** | **Compliant (No Gap)** | Maintain current control operations and periodic review schedule. |
| **1** | **Low Priority** | Remediate in **Phase 3 (Long-Term / 6–12 Months)** via documentation updates, standardization, or minor configuration tuning. |
| **2** | **Medium Priority** | Remediate in **Phase 2 (Short-Term / 1–6 Months)** by expanding partial technical controls or formalizing operational workflows. |
| **≥ 3** | **High / Critical Priority** | Remediate in **Phase 1 (Immediate / 0–30 Days)** as an urgent risk reduction priority (e.g., enforcing company-wide MFA, drafting an IR plan, testing backups). |
