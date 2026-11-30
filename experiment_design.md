# Salon Business Analytics
## A/B Experiment Design

### 1. Business Goal

To check if a new salon idea increases customer retention and revenue without increasing no-shows.

We will compare two groups:

- **Control Group:** Uses the old business strategy.
- **Treatment Group:** Uses the new business strategy.

### 2. Hypotheses

**Main Metric: Customer Retention**

- H0: Retention is the same in both groups.
- H1: Retention is different in both groups.

**Second Metric: Revenue per Visit**

- H0: Revenue is the same in both groups.
- H1: Revenue is different in both groups.

**Safety Metric: No-Show Rate**

- H0: No-show rates are the same.
- H1: No-show rates are different.

### 3. Experiment Plan

- 50% Control and 50% Treatment.
- Customers are assigned randomly.
- Main metric: 30-day retention.
- Second metric: Revenue per visit.
- Safety metric: No-show rate.
- Follow-up: 30 days per customer.

Customers will stay in their original groups during the test.

### 4. Sample Size Calculation

The calculation uses:

- Starting retention: 41.56%.
- Expected retention: 46.56%.
- Expected improvement: 5 percentage points.
- Significance level: 5%.
- Power: 80%.
- Group ratio: 50:50.

Required sample:

- Control: 1,546 customers.
- Treatment: 1,546 customers.
- Total: 3,092 customers.

Our simulated dataset has 24,000 customers, with 12,000 in each group.

### 5. Experiment Duration

Each customer needs 30 days of follow-up.

The total time depends on how quickly customers join the experiment. The exact time cannot be calculated without this information.

### 6. Data Checks

We will:

- Check missing and duplicate data.
- Count customers in both groups.
- Check Sample Ratio Mismatch (SRM).
- Compare customer details.
- Check random assignment.
- Make sure results are measured in the same way.

### 7. Data Analysis

We will:

1. Calculate retention, revenue and no-show rates.
2. Compare both groups.
3. Calculate 95% confidence intervals.
4. Perform statistical tests.
5. Check randomisation and SRM.
6. Compare different customer groups.
7. Use regression to check the results again.

The analysis will use the groups customers were first assigned to.

### 8. Decision Rules

**GO:** Results show improvement without serious harm.

**NO-GO:** The new strategy causes a clear problem.

**EXTEND:** More data or testing time is needed.

Both the size of the improvement and statistical results will be considered.

### 9. Possible Problems

Results may be affected by:

- Festivals and seasons.
- Discounts and offers.
- Price changes.
- Staff changes.
- Customer behaviour.
- Competitors.
- Changes in popular services.

These factors should be checked during the experiment.

### 10. Assumptions and Limitations

- Customers are assigned randomly.
- Results are measured equally.
- One customer's treatment does not affect another.
- The 30-day retention measure is suitable.
- Some customer IDs are missing.
- Other unknown factors may affect results.
- Sample size depends on the planning assumptions.

All project data is simulated, not real salon data. Therefore, results do not prove actual business performance.

### 11. Final Recommendation

The simulated results show better retention and revenue.

However, more real-world testing is needed. Regression adjustment did not improve accuracy, and the DiD results need careful checking.

A small real-world test is recommended before a full launch.

**Final Decision: GO WITH MONITORING.**
