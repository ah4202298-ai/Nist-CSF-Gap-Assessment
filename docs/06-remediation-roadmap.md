# 06 — 90-Day NIST CSF 2.0 Remediation Roadmap

## 1. Purpose
This roadmap sequences all **15 prioritized control gaps (`GAP-01` to `GAP-15`)** identified in `04-gap-analysis.xlsx` into an actionable **90-day execution plan** for **CHMart**. Actions are grouped into three 30-day delivery waves and sorted within each phase by **Severity (`Critical` → `High` → `Medium`)** and **Implementation Effort (`Low` → `Medium` → `High`)**.

---

## 2. Phase 1: Days 1 to 30 — Quick Wins & Critical Risk Reduction
*Focus: Eliminating immediate account takeover, uncontained breach, and alert blindness risks with high-leverage technical and policy controls.*

| Priority | Gap ID | CSF Subcategory | Severity | Effort | Remediation Action | Owner (Role) | Success Measure |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **1** | **GAP-01** | `PR.AA-03` | **Critical** | **Low** | Enable and enforce MFA via Microsoft Entra ID Conditional Access for 100% of CHMart employees, support staff, and contractors (eliminating password-only logins). | IT Infrastructure & IAM Lead | **100% MFA enrollment** across all active Entra ID accounts; zero non-admin password-only sign-ins permitted. |
| **2** | **GAP-05** | `DE.AE-06` | **Critical** | **Low** | Define P1–P4 alert severity thresholds and configure automated real-time alert routing (email/Slack/on-call webhook) from cloud and firewall logs to IT responders. | Security Operations (SOC) Lead | Automated alert notifications delivered within **< 5 minutes** of P1/P2 trigger; 100% alert routing test pass rate. |
| **3** | **GAP-03** | `RS.CO-02` | **Critical** | **Low** | Establish breach notification thresholds, internal legal/executive escalation contacts, and pre-approved customer/regulator notification templates. | GRC & Compliance Lead / Legal Counsel | Signed Breach Notification SOP and pre-approved templates stored in the Incident Response repository. |
| **4** | **GAP-02** | `RS.MA-01` | **Critical** | **Medium** | Draft, approve, and publish a formal **Incident Response (IR) Plan** defining incident lifecycle phases, escalation SLAs, and third-party coordination rules. | Security Operations (SOC) Lead | Executive-signed IR Plan published; **100% of IT/Engineering leads** complete initial walkthrough. |
| **5** | **GAP-08** | `RS.MI-01` | **High** | **Medium** | Create standardized step-by-step containment playbooks for top e-commerce threats (phishing, compromised account, malware, web exploit). | Security Operations (SOC) Lead | **4 core containment playbooks** approved and validated via a 1-hour tabletop drill. |

---

## 3. Phase 2: Days 31 to 60 — Core Operational & Recovery Controls
*Focus: Closing operational blind spots across backup verification, log correlation, disaster recovery, and forensic readiness.*

| Priority | Gap ID | CSF Subcategory | Severity | Effort | Remediation Action | Owner (Role) | Success Measure |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **6** | **GAP-06** | `RC.RP-03` | **High** | **Low** | Execute a full-database restoration test from automated daily snapshots into an isolated staging environment and verify checksum integrity. | Database & Cloud Operations Lead | Signed **Backup Restore Test Report** confirming data integrity and restoration within target RPO (< 24h) and RTO (< 4h). |
| **7** | **GAP-09** | `RC.RP-01` | **High** | **Medium** | Draft and approve a formal **Disaster Recovery (DR) Plan** establishing Tier-1 recovery sequence (storefront, customer DB, payment API) and failover roles. | IT Infrastructure & Cloud Lead | Approved DR Plan published with defined RTO/RPO targets for all critical production assets (`A01`–`A14`). |
| **8** | **GAP-07** | `DE.AE-02` | **High** | **High** | Centralize firewall, AWS VPC, and Entra ID logs into a SIEM workspace, enable high-risk correlation rules, and institute a daily alert triage workflow. | Security Operations (SOC) Lead | **100% of production servers and cloud logs** ingested into SIEM; daily alert triage log maintained with < 24h SLA. |
| **9** | **GAP-14** | `RS.AN-03` | **Medium** | **Low** | Standardize forensic evidence preservation procedures (snapshot isolation, log hashing, chain-of-custody log) and a Post-Incident Review (PIR) template. | Security Operations (SOC) Lead | Approved Forensic Evidence Handling SOP and PIR template integrated into the IR Plan. |
| **10** | **GAP-15** | `RC.CO-03` | **Medium** | **Low** | Implement a structured outage and recovery communication protocol with pre-defined stakeholder update intervals and external status page procedures. | IT Service Delivery Manager | Approved Recovery Communication Plan with tested status page update workflow. |

---

## 4. Phase 3: Days 61 to 90 — Governance, Awareness & Program Maturity
*Focus: Institutionalizing human-layer defense, formal governance ownership, data classification, and third-party risk management.*

| Priority | Gap ID | CSF Subcategory | Severity | Effort | Remediation Action | Owner (Role) | Success Measure |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **11** | **GAP-04** | `PR.AT-01` | **Critical** | **Medium** | Roll out mandatory security awareness onboarding, annual training modules, and the first baseline simulated phishing campaign across all ~120 staff. | GRC & Compliance Lead / HR Manager | **≥ 95% employee training completion** within 30 days; baseline phishing click rate recorded for quarterly tracking. |
| **12** | **GAP-11** | `GV.RR-02` | **Medium** | **Low** | Publish an executive-approved **Cybersecurity RACI Matrix** formally assigning control ownership across IT, Engineering, HR, and Leadership. | GRC & Compliance Lead | Signed RACI Matrix acknowledged by all department heads; quarterly access and control review calendar scheduled. |
| **13** | **GAP-10** | `GV.RM-01` | **Medium** | **Medium** | Establish an executive-approved **Cybersecurity Risk Management Strategy & Risk Appetite Statement** aligned with CHMart's business objectives. | Executive Sponsor (COO / CTO) & GRC Lead | Signed Risk Management Policy and initial quarterly executive risk review minutes recorded. |
| **14** | **GAP-13** | `ID.AM-07` | **Medium** | **Medium** | Approve a 4-tier **Data Classification Policy** (`Public`, `Internal`, `Confidential`, `Restricted`) and tag customer PII, order databases, and cloud storage buckets. | Data Governance / Engineering Lead | **100% of production databases and S3/cloud buckets** tagged with sensitivity labels and enforced access rules. |
| **15** | **GAP-12** | `GV.SC-04` | **Medium** | **Medium** | Implement a **Third-Party Vendor Risk Management (TPRM) SOP** requiring security questionnaires and SOC 2 / ISO 27001 evidence reviews before supplier onboarding. | GRC & Compliance Lead / Procurement | Vendor Risk Register populated for all existing critical SaaS/API vendors; 100% of new suppliers vetted pre-contract. |

---

## 5. Projected 90-Day Maturity Score Improvement
Executing all 15 remediation items closes **100% of Critical, High, and Medium gaps (`Gap ≥ 2`)**, raising CHMart's enterprise-wide NIST CSF 2.0 average maturity score from **1.50 to 2.92** (within **0.16 points** of full Target Posture):

| NIST CSF 2.0 Function | Baseline Avg Score (Day 0) | Target Score | Projected 90-Day Score | Net Improvement | Key 90-Day Milestones Achieved |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Govern (GV)** | `1.25` | `3.00` | **`2.75`** | `+1.50` | Risk appetite approved (`GV.RM-01`), RACI published (`GV.RR-02`), TPRM vendor vetting active (`GV.SC-04`). |
| **Identify (ID)** | `1.75` | `3.00` | **`2.25`** | `+0.50` | Customer PII & databases classified (`ID.AM-07`); minor Gap=1 asset/vuln tuning queued for Day 90+. |
| **Protect (PR)** | `2.00` | `3.25` | **`3.25`** | `+1.25` | **100% Target Achieved:** Universal Entra ID MFA enforced (`PR.AA-03`) and ≥95% staff awareness training (`PR.AT-01`). |
| **Detect (DE)** | `1.25` | `3.00` | **`2.75`** | `+1.50` | SIEM correlation & daily triage live (`DE.AE-02`), automated P1–P4 alert escalation active (`DE.AE-06`). |
| **Respond (RS)** | `0.75` | `3.00` | **`3.00`** | `+2.25` | **100% Target Achieved:** IR Plan (`RS.MA-01`), breach SOP (`RS.CO-02`), playbooks (`RS.MI-01`), and forensics SOP (`RS.AN-03`). |
| **Recover (RC)** | `1.50` | `3.25` | **`3.25`** | `+1.75` | **100% Target Achieved:** DR Plan approved (`RC.RP-01`), backup restore drill verified (`RC.RP-03`), recovery comms live (`RC.CO-03`). |
| **OVERALL CHMART AVG** | **`1.50`** | **`3.08`** | **`2.92`** | **`+1.42`** | **All 15 Priority Gaps (`GAP-01`–`GAP-15`) closed; remaining 4 minor gaps (`Gap = 1`) move to continuous maintenance.** |
