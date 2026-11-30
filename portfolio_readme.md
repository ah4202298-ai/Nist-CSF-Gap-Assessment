# NIST CSF 2.0 Cybersecurity Gap Assessment & Remediation Roadmap

![CHMart Cybersecurity Posture: Current vs. Target Maturity by Function](assets/csf-maturity-chart.png)

## 1. Goal
The goal of this project is to conduct an end-to-end **NIST Cybersecurity Framework (CSF) 2.0 Gap Assessment** for a mid-sized e-commerce organization, quantify control maturity across all six core functions (**Govern, Identify, Protect, Detect, Respond, Recover**), map findings to **SOC 2** and **ISO/IEC 27001:2022**, and deliver an executive-ready **90-day remediation roadmap** with audit verification criteria.

---

## 2. Fictional Company Scenario
**CHMart** is a regional e-commerce and retail operations company with approximately **120 employees** across Engineering, IT Operations, Customer Support, Finance, and Warehouse/Logistics. 

* **In-Scope Systems & Data:** Cloud e-commerce storefront, customer and order databases, payment gateway APIs, Microsoft Entra ID, AWS cloud infrastructure, corporate endpoints, and GitHub source repositories handling customer Personally Identifiable Information (PII), transaction records, and employee HR data.
* **Continuation from Project 1:** Organizational context, asset inventory (`A01`–`A14`), and baseline risk register build directly upon **[Project 1: ISO/IEC 27001:2022 Risk Assessment](https://github.com/ah4202298-ai/ISO-27001-Risk-Assessment-GRC-)**.

---

## 3. Frameworks & Standards Used
* **NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29):** Core maturity assessment across all 6 functions (`GV`, `ID`, `PR`, `DE`, `RS`, `RC`) and 24 selected subcategories using a 0–4 maturity scoring model.
* **AICPA SOC 2 Trust Services Criteria:** Cross-mapped against Common Criteria (`CC1`–`CC9`), Confidentiality (`C1`), and Availability (`A1`) for service organization audit readiness.
* **ISO/IEC 27001:2022:** Cross-mapped against Annex A organizational, people, physical, and technological controls to maintain continuity with Project 1.

---

## 4. What I Did
1. **Defined Assessment Scope & Baseline Assumptions (`docs/01-scope-and-assumptions.md`):** Established technical boundaries, data classifications, and realistic current-state operational assumptions (admin-only MFA, unreviewed logs, untested backups, no formal IR plan).
2. **Built a 0–4 Maturity Scoring Model (`docs/02-scoring-model.md`):** Defined clear evidence criteria from *0 (Not Implemented)* to *4 (Measured & Continuously Improved)* and set risk-based target scores (`3.08` overall target).
3. **Scored 24 Subcategories Across 6 Functions (`docs/03-csf-assessment.xlsx`):** Evaluated 4 subcategories per function using live `=Target - Current` gap formulas and `AVERAGEIF` rollups.
4. **Conducted Audit-Ready Gap Analysis (`docs/04-gap-analysis.xlsx` & `.pdf`):** Documented all **15 priority gaps (`Gap ≥ 2`)**, business impacts, severity ratings, and exact **Expected Audit Evidence** artifacts an auditor would request.
5. **Created a Multi-Framework Crosswalk (`docs/05-crosswalk.xlsx`):** Mapped all 24 NIST CSF 2.0 subcategories to SOC 2 Criteria and ISO/IEC 27001:2022 Annex A controls, identifying 87.5% full overlap and 12.5% partial overlap.
6. **Sequenced a 90-Day Remediation Roadmap (`docs/06-remediation-roadmap.md` & `.pdf`):** Organized all 15 gaps into three 30-day delivery waves sorted by severity and effort, complete with role owners, success metrics, and projected 90-day maturity gains.
7. **Delivered a CEO-Level Executive Summary & Visuals (`docs/07-executive-summary.md` & `.pdf`):** Translated technical gaps into plain business language, budget approvals, and visual charts stored in `assets/`.

---

## 5. Key Findings
* **Overall Baseline Maturity: `1.50 / 4.00`** *(Target: `3.08 / 4.00`)* — Strongest in **Protect (`2.00`)** due to enforced TLS 1.2/1.3 encryption and server patching, and weakest in **Respond (`0.75`)**, **Govern (`1.25`)**, and **Detect (`1.25`)**.
* **15 Priority Gaps (`Gap ≥ 2`) Identified:** **5 Critical**, **4 High**, and **6 Medium** severity gaps across the 24 evaluated controls (with **13 controls** scoring 0–1 on the control heatmap).
* **Top 3 Organizational Risks:**
  1. **Password-Only Employee Logins (`PR.AA-03`):** MFA is restricted to admins, leaving ~120 staff accounts vulnerable to phishing and credential theft.
  2. **Absent Incident Response & Breach Notification Plans (`RS.MA-01`, `RS.CO-02`):** No approved response playbook or legal/customer notification workflow exists.
  3. **Unverified Backups & Unmonitored Security Logs (`RC.RP-03`, `DE.AE-02`, `DE.AE-06`):** Daily backups are never tested for restoration, and security alerts lack active triage or automated escalation.
* **Projected 90-Day Impact:** Completing the 90-day roadmap closes all 15 priority gaps and lifts CHMart’s overall maturity score from **`1.50` to `2.92 / 4.00`**.

---

## 6. Repository Structure
```text
Nist-CSF-Gap-Assessment/
├── README.md                          # Project overview, findings & visual dashboard
├── assets/
│   ├── csf-maturity-chart.png         # Current vs. Target maturity bar chart
│   └── csf-assessment-heatmap.png     # Color-coded 24-control maturity heatmap
└── docs/
    ├── 01-scope-and-assumptions.md    # Organizational scope & baseline assumptions
    ├── 02-scoring-model.md            # 0–4 maturity scale & target rationale
    ├── 03-csf-assessment.xlsx         # 24-subcategory scoring workbook & dashboard
    ├── 04-gap-analysis.xlsx           # Audit gap register with Expected Evidence
    ├── 04-gap-analysis.pdf            # Exported PDF audit gap register
    ├── 05-crosswalk.xlsx              # NIST CSF 2.0 ↔ SOC 2 ↔ ISO 27001:2022 mapping
    ├── 06-remediation-roadmap.md      # 30/60/90-day prioritized action plan
    ├── 06-remediation-roadmap.pdf     # Exported PDF 90-day remediation roadmap
    ├── 07-executive-summary.md        # Non-technical CEO executive briefing
    └── 07-executive-summary.pdf       # Exported PDF executive summary
```

---

## 7. Skills Demonstrated
* **Cybersecurity Governance & Risk Management:** NIST CSF 2.0 implementation, capability maturity modeling (0–4), risk prioritization, and executive reporting.
* **Audit & Compliance Readiness:** Defining verifiable audit evidence artifacts, control gap analysis, and multi-framework crosswalk mapping (NIST CSF 2.0, SOC 2, ISO/IEC 27001:2022).
* **Security Program Planning:** Translating technical control deficiencies into phased 30/60/90-day operational roadmaps with clear ownership, KPIs, and budget estimates.

---

## Disclaimer
*CHMart is a fictional company created exclusively for cybersecurity GRC portfolio demonstration purposes. All organizational metrics, baseline security assumptions, and assessment findings represent a simulated case study.*