# 01 — Scope and Baseline Assumptions

## 1. Purpose
This document defines the organizational scope, technical boundaries, assumed baseline security posture, and maturity scoring methodology for the **NIST Cybersecurity Framework (CSF) 2.0 Gap Assessment** conducted for **CHMart**.

---

## 2. Organization Overview & Assessment Scope
CHMart is a mid-sized regional e-commerce and retail operations company. Full organizational context, asset inventory (`A01`–`A14`), and ISO/IEC 27001:2022 risk baseline are documented in Project 1:
* **Project 1 Repository:** [ISO-27001-Risk-Assessment-GRC-](https://github.com/ah420/ISO-27001-Risk-Assessment-GRC-)

| Parameter | Scope Details |
| :--- | :--- |
| **Organization Name** | CHMart (E-Commerce & Retail Operations) |
| **Company Size** | ~120 employees (Engineering, IT Operations, Customer Support, Finance, Warehouse/Logistics) |
| **In-Scope Systems** | Cloud e-commerce web storefront, customer & order database (MySQL/PostgreSQL), payment gateway API integrations, Identity Provider (Microsoft Entra ID), internal corporate endpoints (Windows/Linux), cloud infrastructure (AWS), and GitHub source repositories |
| **In-Scope Data Types** | Customer Personally Identifiable Information (PII: names, emails, phone numbers, shipping addresses), order/transaction records, employee HR/payroll records, authentication credentials/tokens, and proprietary application source code |
| **Out-of-Scope** | Physical third-party courier/logistics facilities, external payment processor PCI-DSS cardholder data environment (outsourced via tokenized API), and personal BYOD devices not enrolled in MDM |
| **Framework Baseline** | NIST Cybersecurity Framework (CSF) 2.0 (Functions: **GV, ID, PR, DE, RS, RC**) |

---

## 3. Assumed Current Security State (Baseline)
To establish an objective baseline for identifying control gaps across NIST CSF 2.0 subcategories, the following current operational state is assumed prior to remediation:

* **Governance & Risk Management (GV):**
  * Basic acceptable use and access policies exist, but there is no formal enterprise-wide cybersecurity strategy aligned with executive risk appetite.
  * Cybersecurity roles and responsibilities are informally shared among IT staff with no dedicated CISO or GRC committee.
  * Third-party/vendor risk assessments are not performed prior to onboarding SaaS or API suppliers.
* **Asset & Risk Identification (ID):**
  * Core servers and cloud instances are tracked in a static spreadsheet, but automated asset discovery and software bill of materials (SBOM) tracking do not exist.
  * Data classification (Public, Internal, Confidential, Restricted) is undocumented across databases and file shares.
* **Identity, Access & Data Protection (PR):**
  * Multi-Factor Authentication (MFA) is enforced **only for privileged/admin accounts**; standard employees and customer support staff rely on password-only authentication.
  * Access reviews are ad-hoc; offboarded employee accounts are occasionally revoked late.
  * Encryption in transit (TLS 1.2+) is enabled on public web endpoints, while database-level encryption at rest and key rotation are inconsistent.
  * There is **no formal security awareness or phishing simulation training** program for employees.
* **Detection & Continuous Monitoring (DE):**
  * System, firewall, and cloud logs are collected locally or in basic cloud storage, **but no centralized SIEM correlation or active log review** takes place.
  * Endpoint Detection and Response (EDR) is deployed on production servers only, leaving employee workstations unmonitored.
* **Incident Response & Recovery (RS / RC):**
  * There is **no formal Incident Response (IR) Plan**, escalation matrix, or post-incident lessons-learned process.
  * Automated daily backups run for production databases, **but backup restoration and disaster recovery (DR) tests are never performed**.

---

## 4. Control Maturity Scoring Scale (0–4)
Each in-scope NIST CSF 2.0 subcategory will be evaluated in **Phase 3** using a **0 to 4 Implementation Tier / Maturity Scale**, comparing **Current State** against a defined **Target State**:

| Score | Rating | Definition & Evidence Criteria |
| :---: | :--- | :--- |
| **0** | **Not Implemented (Non-Existent)** | No policy, process, or technical control exists; activity is completely absent. |
| **1** | **Initial / Ad-Hoc** | Practices exist informally on a reactive, case-by-case basis with no documented policy, consistency, or ownership. |
| **2** | **Developing / Partial** | Documented policies or technical controls exist in part (e.g., MFA for admins only) but are inconsistently applied across the environment. |
| **3** | **Defined / Managed** | Standardized, documented policies and technical controls are consistently enforced across all in-scope systems with assigned ownership. |
| **4** | **Optimized / Continuously Improved** | Controls are fully automated, continuously monitored with metrics/KPIs, regularly tested (e.g., DR drills, tabletop exercises), and audited. |

### Gap Calculation Formula
`Gap Score = Target Maturity Score - Current Maturity Score`

* **Gap = 0:** Control meets target posture (No remediation required).
* **Gap = 1:** Minor enhancement or documentation/testing needed (**Low Priority**).
* **Gap = 2:** Significant partial control gap requiring process/technical expansion (**Medium Priority**).
* **Gap ≥ 3:** Critical control absence posing severe confidentiality, integrity, or availability risk (**High / Critical Priority**).
