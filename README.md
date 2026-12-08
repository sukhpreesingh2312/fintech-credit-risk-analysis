# Credit Risk Analysis for a Digital Lender

**IBM Data Analyst Professional Certificate — Capstone Project (Fintech)**

An analysis of 32,000+ personal loans to find which borrowers are most likely to default, check whether interest rates reflect that risk, and design a simple, explainable rule to reduce losses. The project uses only the tools taught in the IBM Data Analyst Professional Certificate: Python (pandas, NumPy, Matplotlib, seaborn), SQL (SQLite), statistics (correlation, p-values, ANOVA) and linear regression.

📓 **Notebook:** [`credit_risk_analysis.ipynb`](credit_risk_analysis.ipynb)

📄 **Data Findings Report (PDF):** [`report/Data_Findings_Report.pdf`](report/Data_Findings_Report.pdf)

👤 **Author:** Sukhpreet Singh · [LinkedIn](https://www.linkedin.com/in/sukhpreetsingh23/)

---

## Business problem

A digital lending platform approves personal loans online, and about **1 in 5 loans defaults**. The credit team asked three questions:

1. **Who defaults?** Which borrower and loan characteristics are linked to higher default rates?
2. **Is pricing right?** Do interest rates rise in line with risk across loan grades A–G?
3. **What should change?** Which simple rules can flag risky applications?

## Data

[Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) (Kaggle): 32,581 loans with borrower age, income, home ownership, employment length, loan purpose, grade, amount, interest rate, prior default and loan outcome.

## Approach

| Step | What was done |
|---|---|
| Data wrangling | Removed 165 duplicates and 7 rows with impossible values (e.g. age 144); filled missing employment length with the median and missing interest rates with the median of each loan grade; IQR outlier check; binning (income, loan-to-income, age); dummy variables; min-max normalization |
| Exploratory analysis | Default rates by segment, pivot tables, heatmaps, box plots, Pearson correlation with p-values, ANOVA |
| SQL | Loaded the clean data into SQLite and queried default rates, amounts lent and high-risk segments |
| Regression | Simple and multiple linear regression to see what drives the interest rate (R², MSE, train/test split) |
| Risk rule | Combined four easy-to-check warning signs into a risk-flag count and measured its effect |

## Key findings

![Default rate by loan grade](images/default_rate_by_grade.png)

- **Loan size relative to income is the strongest warning sign.** Loans under 20% of income default about 12–15% of the time; loans at 30% or more of income default 62–74% of the time.
- **Lower income, renting and a past default all raise risk.** Borrowers earning under $30k default 47% of the time (vs 9% above $100k). Renters default 32% of the time (vs 8% for owners). A prior default doubles the risk (38% vs 18%).
- **Grades D–G are under-priced.** From grade C to D the default rate jumps from 21% to 59%, but the interest rate rises by only 1.9 points.

![Default rate by segment](images/default_rate_by_segment.png)

- **Rates depend almost only on grade.** A regression on grade alone explains 88% of interest-rate variation (R² = 0.880). Adding loan-to-income, renting, prior default, income and job length barely helps (R² = 0.881), so these strong risk signals are not priced in.

![Default rate by grade and home ownership](images/grade_home_heatmap.png)

## A simple risk-flag rule

Four flags: **grade D or worse**, **loan ≥ 30% of income**, **renter**, **prior default**.

| Flags | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Default rate | 6% | 13% | 55% | 75% | 99% |

Declining applications with **3 or more flags** turns away 6.6% of applicants, avoids **23.5% of all defaults**, and lowers the default rate from **21.9% to 17.9%**.

![Default rate by number of risk flags](images/risk_flags.png)

## Recommendations

1. Add an affordability cap: review loans above 30% of income, and decline those above 40% unless strongly justified.
2. Re-price grades D–G, or tighten approval for them.
3. Use the risk-flag count in approvals: decline 3+ flags, and review or adjust 2-flag applications.
4. Price in home ownership and income, not only the grade.
5. Re-run the analysis monthly to track results.

## Limitations

The data is a public sample, not a real lender's loan book, and it contains some unusually sharp patterns, so thresholds should be validated on company data. The results show associations, not causes. There are no dates, so trends over time cannot be checked.

## Data findings report

The full write-up for business stakeholders follows the IBM report structure: executive summary, introduction, methodology, results, discussion, conclusion and recommendations, and appendix. Read it here: [Data Findings Report (PDF)](report/Data_Findings_Report.pdf).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook credit_risk_analysis.ipynb
```

The notebook downloads the dataset from a public copy. If the link stops working, download `credit_risk_dataset.csv` from Kaggle, place it next to the notebook, and change the loading cell to `pd.read_csv('credit_risk_dataset.csv')`.

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · SciPy · scikit-learn · SQLite · Jupyter Notebook

## Contact

**Sukhpreet Singh** — [LinkedIn](https://www.linkedin.com/in/sukhpreetsingh23/) · [GitHub](https://github.com/sukhpreesingh2312)
