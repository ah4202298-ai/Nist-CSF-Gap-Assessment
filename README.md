# NIST CSF 2.0 Cybersecurity Gap Assessment & Remediation Roadmap

![CHMart NIST CSF 2.0 Maturity Radar: Baseline vs. 90-Day Target](assets/csf-maturity-chart.png)

## Goal
Conduct an end-to-end **NIST Cybersecurity Framework (CSF) 2.0 Gap Assessment** for a mid-sized e-commerce organization, quantify control maturity across all six core functions (**Govern, Identify, Protect, Detect, Respond, Recover**), cross-map evaluated controls to **SOC 2** and **ISO/IEC 27001:2022**, and deliver an executive-ready **90-day remediation roadmap** backed by auditable evidence requirements.

---

## Fictional Company Scenario
**CHMart** is a ~120-employee regional e-commerce and retail company operating a cloud storefront, customer and order databases, tokenized payment gateway integrations, and Microsoft Entra ID corporate identities.
* **Prerequisite Baseline (Project 1):** Full organizational context, asset inventory (`A01`–`A14`), and ISO/IEC 27001:2022 risk baseline are documented in [**ISO-27001-Risk-Assessment-GRC-**](https://github.com/ah4202298-ai/ISO-27001-Risk-Assessment-GRC-).

---

## Frameworks Used
* **NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29):** Core assessment structure spanning **Govern (GV)**, **Identify (ID)**, **Protect (PR)**, **Detect (DE)**, **Respond (RS)**, and **Recover (RC)**.
* **ISO/IEC 27001:2022:** Annex A security controls and ISMS management clauses mapped in the multi-framework crosswalk.
* **AICPA SOC 2 Trust Services Criteria (TSC):** Common Criteria (`CC1`–`CC9`), Confidentiality (`C1`), and Availability (`A1`) mapped for audit evidence reuse.

---

## What I Did
1. **Defined Assessment Scope & Baseline Assumptions (`docs/01-scope-and-assumptions.md`):** Established technical boundaries, in-scope data types (customer PII, transaction records, source code), and baseline security posture assumptions.
2. **Built a 0–4 Maturity Scoring Model (`docs/02-scoring-model.md`):** Defined scoring criteria (`0 = Not Implemented` to `4 = Measured & Continuously Improved`), risk-adjusted target scores (`3.00–3.25`), and gap prioritization rules (`Gap = Target - Current`).
3. **Evaluated 24 CSF 2.0 Subcategories (`docs/03-csf-assessment.xlsx`):** Assessed 4 subcategories across each of the 6 core functions with live Excel formulas (`AVERAGEIF`, conditional formatting) and a maturity dashboard.
4. **Conducted Audit-Focused Gap Analysis (`docs/04-gap-analysis.xlsx` & `.pdf`):** Documented all **15 gaps with `Gap ≥ 2`** (`GAP-01` to `GAP-15`), business impact, severity ratings, and concrete **Expected Evidence** artifacts an auditor would request.
5. **Created a Multi-Framework Crosswalk (`docs/05-crosswalk.xlsx`):** Mapped all 24 evaluated NIST CSF 2.0 subcategories to **SOC 2 TSC** and **ISO/IEC 27001:2022 Annex A**, analyzing overlap (`87.5% Full`, `12.5% Partial`) and structural divergences.
6. **Designed a 90-Day Remediation Roadmap (`docs/06-remediation-roadmap.md` & `.pdf`):** Sequenced all 15 gaps into three 30-day sprints (Quick Wins, Core Controls, Program Maturity) sorted by severity and effort, complete with owners and success metrics.
7. **Delivered Executive Reporting & Visuals (`docs/07-executive-summary.md` & `.pdf`, `assets/`):** Translated technical findings into a jargon-free CEO briefing with a radar chart, bar chart, and color-coded control heatmap.

---

## Key Findings
* **Baseline Maturity Score:** **1.50 / 4.00** enterprise average against a **3.08** target posture (overall average gap of **1.58**).
* **Function Breakdown:**
  * **Respond (`0.75`):** Weakest function due to the absence of a formal Incident Response Plan (`RS.MA-01`), containment playbooks (`RS.MI-01`), and breach notification procedures (`RS.CO-02`).
  * **Govern (`1.25`) & Detect (`1.25`):** Lacks executive risk appetite approval (`GV.RM-01`), RACI ownership (`GV.RR-02`), vendor vetting (`GV.SC-04`), SIEM triage (`DE.AE-02`), and automated alert escalation (`DE.AE-06`).
  * **Recover (`1.50`) & Identify (`1.75`):** Daily backups run but restoration drills are never tested (`RC.RP-03`); customer PII lacks formal data classification (`ID.AM-07`).
  * **Protect (`2.00`):** Strongest baseline due to enforced TLS 1.2/1.3 (`PR.DS-02`) and server patching (`PR.PS-01`), offset by admin-only MFA (`PR.AA-03`) and zero staff security training (`PR.AT-01`).
* **Prioritized Gaps:** **15 total gaps (`Gap ≥ 2`)** — **5 Critical**, **4 High**, and **6 Medium**.
* **90-Day Impact:** Completing the 90-day roadmap closes **100% of Critical, High, and Medium gaps**, raising CHMart's overall maturity from **1.50 to 2.92**.

---

## Skills Demonstrated
* **Governance, Risk & Compliance (GRC):** NIST CSF 2.0 implementation, maturity modeling, control gap analysis, and policy/roadmap authoring.
* **Multi-Framework Compliance Mapping:** Cross-mapping controls across NIST CSF 2.0, ISO/IEC 27001:2022, and SOC 2 Trust Services Criteria.
* **Audit Readiness & Evidence Scoping:** Defining verifiable audit artifacts (Conditional Access configs, signed IR/DR plans, backup restore reports, LMS logs).
* **Executive Communication & Data Visualization:** Translating technical vulnerabilities into business risk, budget/resource approvals, and clear visual dashboards.

---

## Repository Structure
```text
Nist-CSF-Gap-Assessment/
├── assets/
│   ├── csf-radar-chart.png
│   ├── csf-maturity-chart.png
│   └── csf-assessment-heatmap.png
├── docs/
│   ├── 01-scope-and-assumptions.md
│   ├── 02-scoring-model.md
│   ├── 03-csf-assessment.xlsx
│   ├── 04-gap-analysis.xlsx
│   ├── 04-gap-analysis.pdf
│   ├── 05-crosswalk.xlsx
│   ├── 06-remediation-roadmap.md
│   ├── 06-remediation-roadmap.pdf
│   ├── 07-executive-summary.md
│   └── 07-executive-summary.pdf
└── README.md
