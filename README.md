# Healthcare HIPAA Breach Data Governance & Risk Analysis

An exploratory data analysis (EDA) and data governance risk project analyzing HHS Office for Civil Rights (OCR) HIPAA breach filings affecting 500+ individuals (Feb 2024 – Oct 2026).

## Structure
* `data/breach_report.csv` — HHS OCR breach report dataset.
* `notebooks/hipaa_governance_analysis.py` — Part 1 (EDA & data quality audit) followed by Part 2 (third-party/Business Associate risk, entity profiles, and location impact).

## Key Governance Takeaways
* **Cyber / IT Dominance:** `Hacking/IT Incident` accounts for **92.34% (639/692)** of reported cases.
* **Heavy Tail Skewness:** `Individuals Affected` has a median of **5,901.5** vs. a mean of **274,240.7**, driven by large-scale vendor and health-plan incidents.
* **Third-Party Exposure:** Cases with a Business Associate present (`Yes`, 160 incidents) account for **110,409,136** affected individuals compared to **79,365,452** where no Business Associate was flagged (`No`, 532 incidents).
