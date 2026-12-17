# Coupon Insights: Driving Behavior and Coupon Acceptance

An exploratory data analysis project for the Practical Application 5.1 assignment, *Will the Customer Accept the Coupon?* The project studies stated coupon acceptance across coupon categories, with focused investigations of Bar and Coffee House offers.

## Project status

The notebook is prepared to analyze the official course survey data. **The numerical results and figures are not yet populated** because the official `coupons.csv` has not been added to this repository or executed in this environment. No synthetic data or invented findings are used.

## Questions explored

- What is the overall acceptance rate and how does it vary by coupon category?
- How is Bar coupon acceptance associated with prior Bar visitation?
- How does Coffee House acceptance vary with prior visitation and driving context?
- Which associations are worth testing in a controlled campaign?

## Repository structure

```text
.
├── README.md
├── coupon_acceptance_analysis.ipynb
├── requirements.txt
└── data/
    └── README.md
```

## Run locally

1. Download the official `coupons.csv` from the course-provided starter materials.
2. Place it at `data/coupons.csv`.
3. Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter lab coupon_acceptance_analysis.ipynb
```

4. Run all cells from top to bottom. The notebook validates the response field, examines missing data, calculates acceptance rates with sample sizes, creates visualizations, and performs selected chi-square association checks.

## Outcome definition

- `Y = 1`: the respondent accepted the coupon immediately or later before it expired.
- `Y = 0`: the respondent rejected the coupon.

## Interpretation and limitations

Acceptance rates describe stated survey responses, not verified coupon redemption. The data are observational, so statistical associations do not establish causation. Segment sizes and missingness should be reviewed before making targeting decisions. Any proposed campaign should be validated with a holdout group or randomized A/B test.

## Data and attribution

The notebook expects the official course dataset and does not redistribute it. Check the course's terms before publishing the CSV. This repository contains analysis code and documentation; final findings should be written only after running the notebook against the official data.