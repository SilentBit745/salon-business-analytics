# Salon Business Analytics
## Business Decision Memo

**Decision: GO WITH MONITORING**

### 1. Business Objective

Evaluate whether the proposed business strategy improves customer retention and revenue without increasing the no-show rate.

### 2. Key Findings

**A/B Experiment (24,000 simulated participants)**

- Customer retention improved by 5.05 percentage points.
- Revenue per visit increased by ₹59.13.
- No significant change in the no-show rate was detected.
- Randomisation checks found no sample ratio mismatch or significant imbalance in measured baseline characteristics.

**Difference-in-Differences Analysis (22 simulated outlets)**

- Retention improvement: 3.31 percentage points.
- Revenue improvement: ₹77.71 per visit.
- No-show rate reduction: 1.98 percentage points.

**Additional Checks**

- Pre-trend tests supported the assumption for retention and revenue, but the no-show result was borderline.
- Regression adjustment produced a similar retention estimate (+5.031 percentage points), but did not improve precision.

### 3. Risks and Limitations

- All datasets are synthetic and do not represent actual salon customers.
- Unmeasured factors such as promotions, seasonality, staffing and competitor activity may affect results.
- Only 22 outlets were included in the DiD analysis.
- Parallel trends cannot be proven.
- Missing customer IDs may affect retention estimates.
- Segment-level results are exploratory.

### 4. Recommendation

The simulated A/B results support a positive retention and revenue effect. However, the results are not sufficient to justify an immediate real-world rollout.

The recommendation is to proceed with a controlled pilot and monitor performance.

### 5. Recommended Next Steps

1. Run a real-world controlled experiment.
2. Track customer retention, revenue per visit and no-show rate.
3. Monitor seasonal demand, promotions and staffing changes.
4. Collect complete customer and outlet-level data.
5. Review results before expanding the strategy.

**Final Decision: GO WITH MONITORING — validate the findings through real business data before a full rollout.**