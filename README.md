# Salon Business Analytics

A Python project to analyse salon business data and understand business performance.

**Note:** All data used in this project is simulated. It is not real salon data.

## What Is This Project Used For?

This project helps to:

- Understand customer visits.
- Find popular salon services.
- Check customer retention.
- Calculate total revenue.
- Find no-show rates.
- Test new business ideas.
- Compare business results.
- Support better business decisions.

## How It Works

1. **Load Data:** Read salon data from CSV files.
2. **Clean Data:** Check missing values and remove duplicate records.
3. **Analyse Data:** Study appointments, customers, services and revenue.
4. **A/B Testing:** Compare a control group with a treatment group.
5. **Statistical Testing:** Check results using tests and confidence intervals.
6. **Customer Analysis:** Compare results across different customer groups.
7. **DiD Analysis:** Compare business changes between treatment and control outlets.
8. **Visualisation:** Create graphs to understand the results.
9. **Final Decision:** Suggest whether to continue, stop or monitor the business change.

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
2. Customer retention analysis
3. Revenue analysis
4. Service analysis
5. No-show rate analysis
6. A/B testing
7. Sample size calculation
8. Confidence intervals
9. Regression adjustment
10. Randomisation and SRM checks
11. Customer segment analysis
12. Difference-in-Differences
13. Pre-trend testing
14. Data visualisation

## Key Results

- Total appointments: 300,000.
- Customer retention: 85.85%.
- A/B test retention improvement: 5.05 percentage points.
- Revenue per visit increased by ₹59.13.
- No significant change in no-show rate was found.
- DiD showed positive changes in retention and revenue.

## Limitations

- All data is simulated.
- Some customer IDs are missing.
- Only 22 outlets are used in DiD.
- Results may differ with real business data.

## How to Run

**Step 1:** Install the required libraries.

```bash
pip install pandas numpy matplotlib scipy statsmodels
