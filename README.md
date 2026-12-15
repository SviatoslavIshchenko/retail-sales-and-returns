# Retail sales and returns in Python

Where should an online store investigate returns first? This portfolio study uses 12,000 synthetic single-item orders from 2025 to compare return frequency, processing volume and refund exposure.

[Read the three-page report](reports/Retail_Report_Final.pdf) · [Explore the notebook](Retail_Analytics_Final.ipynb) · [View the data](orders.csv)

![Sales before and after refunds](charts/plot3.png)

## What matters for the decision

- **Sales.** The store retained $706,753 of $819,302 after refunds. November led gross sales, while September narrowly led net sales.
- **Workload.** Apparel accounted for 714 of 1,461 returns. Footwear had the highest return rate at 21.7%.
- **Category mix.** The return rate rose 5.44 percentage points from August to November. Applying annual category weights to both months leaves a 4.89-point increase.

![Monthly return rates by product category](charts/plot8.png)

## Proposed experiment

Randomize eligible visitors between the existing apparel size guide and a version with clearer garment measurements. Compare refunds per visitor after the full return window and monitor conversion and net sales per visitor. A hypothetical 10% reduction in apparel fit refunds would retain $2,903 before costs if sales stayed constant.

## Reproduce the analysis

Open Retail_Analytics_Final.ipynb in Google Colab and run all cells. Upload orders.csv to the runtime first to use the supplied file. Without the CSV the notebook regenerates the sample with seed 202612. For local execution use a Python 3.12 Jupyter kernel with the dependencies in requirements.txt. Run from the repository root. The ten charts in charts/ are exported snapshots.

## Data dictionary

| Field | Meaning |
|---|---|
| order_id | Unique order identifier |
| date | Purchase date, used to group cohorts |
| category | One of five product categories |
| paid_usd | Original payment excluding tax and shipping |
| returned | 1 for a full refund within 30 days, otherwise 0 |
| reason | Fit, Preference, Damage, Other or Kept |

All cohorts have complete follow-up. The generator assigns higher return probabilities in November and December. Only apparel and footwear have fit-related returns by design. Validate on actual orders before acting. Refunds alone cannot establish profit impact.
