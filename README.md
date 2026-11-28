
# Salon Business Analytics

A Python project to study salon business data.

**Note:** All data used in this project is simulated. It is not real salon data.

## Project Goals

- Study salon appointments.
- Find popular services.
- Analyse revenue and customer retention.
- Calculate no-show rates.
- Perform A/B testing.
- Compare business results using DiD.
- Understand the results and suggest improvements.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- Jupyter Notebook

## Main Project Files

| File | Purpose |
|---|---|
| `salon_analysis.ipynb` | Complete data analysis |
| `experiment_design.md` | A/B test plan |
| `decision_memo.md` | Final business decision |
| `appointments_raw.csv` | Original appointment data |
| `appointments_cleaned.csv` | Cleaned appointment data |
| `ab_experiment.csv` | A/B test data |
| `historical_did_weekly.csv` | Weekly business data |

## Analysis Performed

1. Data cleaning
2. Basic data analysis
3. Customer retention analysis
4. Revenue analysis
5. A/B testing
6. Sample size calculation
7. Confidence intervals
8. Regression adjustment
9. Randomisation and SRM checks
10. Customer segment analysis
11. Difference-in-Differences
12. Pre-trend testing
13. Data visualisation

## Key Results

- Total appointments: 300,000.
- Customer retention: 85.85%.
- A/B test retention improvement: 5.05 percentage points.
- Revenue per visit increased by ₹59.13.
- No significant change in no-show rate was found.
- DiD showed positive changes in retention and revenue.

## Limitations

- All data is simulated.
- Only 22 outlets are used in DiD.
- Some customer IDs are missing.
- Results may differ with real business data.

## How to Run

Install the libraries:

```bash
pip install pandas numpy matplotlib scipy statsmodels
```

Open `salon_analysis.ipynb` in Jupyter Notebook and run all cells.

## Final Recommendation

**GO WITH MONITORING**

The results look positive in the simulated data. A real-world test is needed before making a final business decision.
