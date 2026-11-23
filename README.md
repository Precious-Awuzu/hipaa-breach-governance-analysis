# HIPAA Data Breach & Governance Risk Analysis (Python)

An exploratory data and governance risk analysis of **692 reportable HIPAA Protected Health Information (PHI) breaches** built in **Python**, identifying dominant threat vectors, systemic security control gaps, and actionable priorities for healthcare compliance and security leaders.

**Tech Stack:** `Python` • `pandas` • `matplotlib` / `seaborn` • `Jupyter Notebook` • `Git / GitHub`

---

## 1. The Why: The Governance & Security Problem
Healthcare organizations steward highly sensitive clinical and personal records, yet reportable breaches continue to expose patients to identity theft, financial fraud, and operational disruption. When breach disclosures accumulate across covered entities and business associates without structured governance analysis, security and compliance teams risk reacting to individual incidents rather than addressing where systemic controls are failing.

**Core Questions Investigated:**
* Which breach vectors account for the highest volume of reportable HIPAA incidents?
* How heavily is healthcare breach risk concentrated in cyberattacks versus internal or physical lapses?
* Where should healthcare governance frameworks, access controls, and vendor oversight focus remediation first?

---

## 2. The How: Analytical & Governance Workflow
To convert raw breach records into repeatable governance intelligence, I built a structured data analysis pipeline in **Python**:

1. **Data Ingestion & Cleaning (`pandas`):**
   * Loaded the HIPAA breach dataset (**692 total breach records**) and audited column schemas, missing values, and category consistency.
   * Standardized categorical labels across breach types to ensure accurate grouping and zero duplicate classifications.
2. **Threat Vector Aggregation (`pandas`):**
   * Segmented and ranked all **692 incidents** by breach category (`Hacking/IT Incident`, `Unauthorized Access/Disclosure`, `Theft`, and `Improper Disposal`) to quantify concentration and relative risk share.
3. **Executive Visualization & Governance Mapping (`matplotlib` / `seaborn`):**
   * Generated clear, stakeholder-ready bar visualizations comparing incident frequency across threat vectors and mapped each category to concrete administrative, physical, and technical safeguards under the HIPAA Security Rule.

---

## 3. The What: Key Findings & Governance Recommendations

| Breach Category | Breach Count | Share of Total (n = 692) | Governance & Security Takeaway |
| :--- | :---: | :---: | :--- |
| **Hacking/IT Incident** | **639** | **92.3%** | Overwhelmingly dominant threat vector; requires strong perimeter defense, MFA, timely vulnerability patching, endpoint detection, and third-party vendor risk management. |
| **Unauthorized Access/Disclosure** | **48** | **6.9%** | Second-largest driver; signals internal access governance gaps requiring strict Role-Based Access Control (RBAC), "minimum necessary" enforcement, and automated audit-log monitoring. |
| **Theft** | **4** | **0.6%** | Low frequency but high impact when unencrypted media is involved; reinforce device encryption and physical workstation security. |
| **Improper Disposal** | **1** | **0.1%** | Isolated operational lapse; maintain certified media destruction and document retention/disposal audits. |

### Strategic Governance Priorities
1. **Prioritize Cyber Resilience & Vendor Oversight:** With **92.3% (639 of 692)** of breaches stemming from Hacking/IT Incidents, governance budgets should prioritize technical safeguards, phishing defense, network segmentation, and Business Associate (BA) security assessments.
2. **Tighten Internal Access Governance:** The **48 Unauthorized Access/Disclosure incidents (6.9%)** highlight the need for periodic user-access recertification and anomaly alerts on Electronic Health Record (EHR) lookups.
3. **Maintain Physical & Media Hygiene:** Although **Theft (4)** and **Improper Disposal (1)** represent under **1%** combined, mandatory full-disk encryption and chain-of-custody disposal procedures prevent easily avoidable reportable breaches.

---

## 4. Repository Contents
* `[insert notebook/script name, e.g., hipaa_breach_analysis.ipynb or analysis.py]` — Python code for data cleaning, aggregation, and visualization.
* `[insert dataset/chart filenames if included]` — Source breach dataset and exported visualizations.
* `README.md` — Executive narrative, methodology, findings table, and governance recommendations.

## How to Reproduce
1. Clone this repository:
   ```bash
   git clone [https://github.com/Precious-Awuzu/hipaa-breach-governance-analysis.git](https://github.com/Precious-Awuzu/hipaa-breach-governance-analysis.git)
