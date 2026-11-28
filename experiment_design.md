# Salon Business Analytics
## A/B Experiment Design Document

### 1. Business Objective

The objective is to evaluate whether a new salon business strategy improves customer retention and revenue without increasing the no-show rate.

The experiment will compare two groups:

- **Control Group:** Continues the existing business strategy.
- **Treatment Group:** Receives the proposed new strategy.

### 2. Hypotheses

**Primary Metric: Customer Retention**

- H0: Customer retention is the same in both groups.
- H1: Customer retention is different between the two groups.

**Secondary Metric: Revenue per Visit**

- H0: Average revenue per visit is the same in both groups.
- H1: Average revenue per visit is different between the two groups.

**Guardrail Metric: No-Show Rate**

- H0: The no-show rate is the same in both groups.
- H1: The no-show rate is different between the two groups.

### 3. Experiment Design

- Allocation: 50% Control and 50% Treatment.
- Random assignment: Customers should be randomly assigned.
- Primary metric: 30-day customer retention.
- Secondary metric: Revenue per visit.
- Guardrail metric: No-show rate.
- Follow-up period: 30 days per participant.

The customer should remain in the originally assigned group throughout the experiment.

### 4. Sample Size and Power Analysis

The sample size calculation uses these assumptions:

- Baseline retention: 41.56%.
- Expected retention: 46.56%.
- Minimum detectable effect: 5 percentage points.
- Significance level: 5%.
- Statistical power: 80%.
- Allocation ratio: 1:1.

The estimated sample size is:

- Control: 1,546 participants.
- Treatment: 1,546 participants.
- Total: 3,092 participants.

The simulated A/B dataset contains 24,000 participants, with 12,000 in each group.

This is larger than the calculated requirement for the planned retention effect.

### 5. Experiment Duration

Each participant requires a 30-day follow-up period.

The total experiment duration depends on the participant recruitment rate.

Since the recruitment rate is not available, the exact recruitment duration cannot be calculated.

### 6. Data Quality Checks

The following checks should be performed:

- Check for missing values and duplicate records.
- Verify the number of participants in each group.
- Check for Sample Ratio Mismatch (SRM).
- Compare baseline customer characteristics.
- Check whether randomisation was properly performed.
- Ensure that outcome measurements are consistent.

### 7. Statistical Analysis Plan

The analysis will include:

1. Calculate retention, revenue per visit and no-show rates for both groups.
2. Calculate the difference between treatment and control.
3. Calculate 95% confidence intervals.
4. Perform statistical tests using a 5% significance level.
5. Check randomisation balance and SRM.
6. Perform exploratory customer segment analysis.
7. Use regression adjustment with pre-treatment customer characteristics as a robustness check.

The primary analysis will follow the original group assignments.

### 8. Decision Rules

**GO:**
Retention improves significantly, revenue does not show meaningful harm, and the no-show rate does not show meaningful deterioration.

**NO-GO:**
The treatment causes a meaningful deterioration in the primary metric or guardrail metrics.

**EXTEND:**
Results are unclear, sample size is insufficient, or more observations are needed.

Business decisions should consider both statistical significance and practical importance.

### 9. Potential Confounders

Factors that may affect salon performance include:

- Seasonality and festivals.
- Discounts and promotional campaigns.
- Changes in service prices.
- Stylist availability and experience.
- Differences in customer behaviour.
- Local demand and competitor activity.
- Differences in service mix.

These factors should be measured and monitored wherever possible.

### 10. Assumptions and Limitations

- Random assignment is properly implemented.
- Customer outcomes are measured consistently.
- Customers do not significantly influence each other's treatment.
- The 30-day retention measure is suitable for evaluating the strategy.
- Missing customer information may affect retention calculations.
- Unmeasured factors may still influence the results.
- The power calculation assumes the stated baseline rate and detectable effect.

The available datasets are synthetic. The results cannot establish actual business performance.

### 11. Final Recommendation

The simulated experiment shows a positive retention and revenue effect.

However, regression adjustment did not improve precision, and the DiD parallel trends assumption requires caution.

A controlled real-world pilot is recommended before a full business rollout.

**Final Decision: GO WITH MONITORING.**