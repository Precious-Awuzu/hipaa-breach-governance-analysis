# US healthcare breaches: frequency, scale and third-party exposure

If a governance team ranks breaches by frequency, it sees how often each category appears. A supplier review raises a different question: how much reported exposure sits in filings that flag a business associate? I used Python to examine both measures across 692 US healthcare breach filings.

Hacking/IT Incident was the most frequent category (639 filings, 92.3%). A business associate was flagged in 23.1% of filings, which accounted for 58.2% of the summed number of individuals affected. The difference between the two groups was smaller for a typical filing.

## Frequency and scale

| Business associate present | Filings | Individuals affected, summed across filings | Median per filing |
| --- | ---: | ---: | ---: |
| Yes | 160 | 110,409,136 | 6,602.5 |
| No | 532 | 79,365,452 | 5,891.5 |

Across all filings, the median was 5,901.5 and the mean was 274,240.7. The largest single filing reported 62,224,658 individuals affected. A few large filings can therefore have a substantial influence on the totals. The same person may appear in more than one filing.

| Recorded breach type | Filings | Share |
| --- | ---: | ---: |
| Hacking/IT Incident | 639 | 92.3% |
| Unauthorized Access/Disclosure | 48 | 6.9% |
| Theft | 4 | 0.6% |
| Improper Disposal | 1 | 0.1% |

![Two heatmaps comparing filing counts by entity and breach type, and median individuals affected by entity type and business associate involvement](governance_heatmaps.png)

## What I would review

- **Supplier oversight.** The concentration of reported exposure in business-associate filings gives a governance team a reason to review which suppliers handle the largest volumes of sensitive information and how incidents are escalated. The flag alone cannot establish who caused a breach.
- **Server access.** Network Server appeared in 528 filings. I would start by asking how access to systems holding large volumes of records is granted, reviewed and revoked.
- **Disclosure controls.** For the 48 unauthorized access or disclosure filings, incident narratives would help distinguish misdirected disclosures from inappropriate access before choosing a control.

## Data and method

The [committed CSV](data/breach_report.csv) contains US HHS Office for Civil Rights breach filings with submission dates from 6 February 2024 to 16 October 2026. The [HHS breach portal](https://ocrportal.hhs.gov/ocr/breach/breach_report_hip.jsf) publishes reports affecting at least 500 individuals. The export date and portal filters are undocumented. The figures describe this extract and cannot establish breach rates across healthcare organisations.

In the [analysis notebook](01_hipaa_eda_and_governance.ipynb), I renamed two portal-generated column headers, checked missing values and exact duplicate rows, and compared counts, totals and medians using pandas. I split multi-location entries before counting locations. A filing can contribute to several locations, so adding those location totals would double-count some exposure.

All 692 web-description fields are blank, limiting conclusions about causes and failed controls. The main results retain all source rows. As a sensitivity check, dropping two exact duplicate rows leaves 690 filings. Hacking/IT Incident still accounts for 637 (92.3%), and business-associate filings still account for 58.2% of summed exposure. The extract does not establish whether identical rows represent separate events.

## Reproduce the analysis

Run these commands in a Python environment, then run all cells in the notebook. The final plotting cell writes [governance_heatmaps.png](governance_heatmaps.png) to the repository root.

```bash
git clone https://github.com/Precious-Awuzu/hipaa-breach-governance-analysis.git
cd hipaa-breach-governance-analysis
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab 01_hipaa_eda_and_governance.ipynb
```
