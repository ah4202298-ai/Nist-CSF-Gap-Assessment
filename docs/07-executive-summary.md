# Executive Summary: CHMart Cybersecurity Readiness Assessment

## Overall Maturity Score: **1.50 / 4.00** *(Target: 3.08)*
CHMart’s core online storefront and production servers have strong basic protections, such as encrypted customer checkouts and regular server updates. However, our day-to-day security processes—like monitoring warning signs, verifying backups, and preparing for emergencies—are largely informal. Raising our overall score to **2.92 within 90 days** will close our most urgent business risks without disrupting daily retail operations.

---

## Top 3 Business Risks
1. **Employee Accounts Are Vulnerable to Password Theft:** Only IT administrators use two-step login verification (Multi-Factor Authentication), while ~120 customer support, finance, and operations staff log in with passwords alone—leaving customer order records exposed if a single employee falls for a fake email.
2. **No Emergency Playbook If an Attack Happens:** CHMart has no formal emergency response plan, clear decision-making chain, or pre-written customer/legal notice templates, meaning a cyberattack or ransomware outage would cause prolonged store downtime and regulatory penalties.
3. **Unverified Backups & Unmonitored Warning Signs:** While daily database backups run automatically, we have never tested restoring them—and although our systems generate security alerts, no one actively reviews them to stop suspicious activity before it causes an outage.

---

## Current vs. Target Security Posture
![CHMart Cybersecurity Posture: Current vs. Target Maturity by Function](../assets/csf-maturity-chart.png)

*(Full 24-control color-coded breakdown available in [`assets/csf-assessment-heatmap.png`](../assets/csf-assessment-heatmap.png).)*

---

## 90-Day Action Plan
* **Days 1–30 (Quick Wins):** Turn on two-step login verification for all employees, set up automatic urgent alert notifications, and publish an approved emergency response plan.
* **Days 31–60 (Core Safeguards):** Run a live test to prove our database backups restore cleanly, finalize a store disaster recovery plan, and centralize daily security alert reviews.
* **Days 61–90 (Company-Wide Habits):** Launch mandatory staff anti-phishing training, assign clear security ownership across departments, and require security checks before hiring new software vendors.

---

## Leadership Decisions & Approvals Required
To execute this 90-day plan on schedule, executive leadership approval is requested for:

| Decision Area | Specific Approval Needed | Estimated Resource / Cost |
| :--- | :--- | :--- |
| **1. Policy & Company-Wide MFA Mandate** | Approve mandatory two-step login verification for all ~120 staff and sign off on the new Emergency Response & Disaster Recovery Plans. | **$0** *(Uses existing Microsoft Entra ID licenses; ~2 weeks internal IT time)* |
| **2. Security Awareness & Phishing Training** | Approve 30 minutes of mandatory employee onboarding/annual training and quarterly simulated phishing checks. | **~$1,800 – $2,400 / year** *(~$15–$20 per employee for cloud training platform)* |
| **3. Centralized Alert Monitoring & Backup Drills** | Authorize centralized cloud log monitoring setup and quarterly off-hours database restoration testing. | **~$3,000 – $4,500 / year** *(Cloud log storage/SIEM ingestion & staging test environment)* |
| **4. Department Ownership (Accountability)** | Formally designate the **IT Infrastructure Lead** (access & recovery), **Security Operations Lead** (monitoring & response), and **GRC Lead** (training, policies & vendor checks) as accountable owners. | **Internal role assignment** *(No new full-time hires required in the first 90 days)* |
