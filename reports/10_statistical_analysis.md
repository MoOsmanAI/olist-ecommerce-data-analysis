# Phase 10 - Statistical Analysis

## Executive Summary

This phase evaluates historical Olist marketplace data using descriptive statistics, hypothesis testing, correlation analysis, regression modelling, statistical power analysis and simulated experiment design.

The findings are observational unless explicitly identified as simulated experimental results.

## Key Statistical Findings

- Multiple freight regression R-squared: 0.6011.
- Late delivery adjusted odds ratio: 7.331.
- Fixed-window retention rate: 0.8803%.
- Required simulated A/B sample: 17,460 customers.

## Business Questions and Recommendations

### 1. Is late delivery associated with dissatisfaction?

**Evidence:** Adjusted odds ratio: 7.331; robust 95% CI: 6.667 to 8.061.

**Conclusion:** Strong adjusted association.

**Recommendation:** Prioritize delivery punctuality and investigate recurring delivery failures.

**Priority:** High

**Evidence strength:** Strong observational

**Source:** Q150, Q152, Q156, Q160, Q161

### 2. Does longer delivery duration relate to dissatisfaction?

**Evidence:** Odds ratio per additional 10 days: 1.548.

**Conclusion:** Longer delivery is associated with higher dissatisfaction odds.

**Recommendation:** Monitor delivery duration alongside promised delivery dates.

**Priority:** High

**Evidence strength:** Strong observational

**Source:** Q156, Q160, Q161

### 3. Can freight charges be explained using product and shipping characteristics?

**Evidence:** Simple regression R2: 0.1529; multiple regression R2: 0.6011.

**Conclusion:** Multiple predictors explain substantially more in-sample freight variability.

**Recommendation:** Develop and validate a multivariable freight estimation model before operational use.

**Priority:** High

**Evidence strength:** Strong in-sample

**Source:** Q156, Q159, Q161

### 4. Are orders involving multiple sellers associated with dissatisfaction?

**Evidence:** Odds ratio per additional seller: 4.180.

**Conclusion:** Multi-seller orders show higher adjusted dissatisfaction odds.

**Recommendation:** Investigate coordination, split shipments and seller-level service quality.

**Priority:** High

**Evidence strength:** Strong observational

**Source:** Q160, Q161

### 5. Does order complexity relate to customer experience?

**Evidence:** Odds ratio per additional unique product: 1.944.

**Conclusion:** More complex orders show higher adjusted dissatisfaction odds.

**Recommendation:** Improve order tracking and investigate fulfillment problems in complex orders.

**Priority:** Medium

**Evidence strength:** Strong observational

**Source:** Q160, Q161

### 6. Does first-order satisfaction improve retention?

**Evidence:** Fixed-window repeat rate: 0.8803%. See retention confidence intervals and Holm-adjusted comparisons.

**Conclusion:** A retention improvement is not established by the historical analysis.

**Recommendation:** Collect complete review timestamps and conduct a controlled retention experiment.

**Priority:** Medium

**Evidence strength:** Inconclusive

**Source:** Q157

### 7. Does first-order delivery punctuality improve retention?

**Evidence:** The fixed-window on-time versus late retention comparison was not significant.

**Conclusion:** Delivery punctuality is associated with reviews, but a retention benefit is not established.

**Recommendation:** Separate customer experience objectives from retention objectives.

**Priority:** Medium

**Evidence strength:** Inconclusive

**Source:** Q157

### 8. Do more installments increase subsequent purchasing?

**Evidence:** Installment count is associated with initial merchandise value, but subsequent purchasing associations were not significant.

**Conclusion:** Installments are related to initial order value; a subsequent purchasing benefit is not established.

**Recommendation:** Evaluate financing policies using actual payment types, controlled experiments and profitability.

**Priority:** Medium

**Evidence strength:** Mixed observational

**Source:** Q156, Q158

### 9. Should a second-purchase discount be introduced?

**Evidence:** Simulated retention uplift: 46.99%. Required break-even relative uplift: 96.10%.

**Conclusion:** Simulated retention improves, but the assumed campaign does not establish profitability.

**Recommendation:** Do not authorize rollout. Test alternative discount levels in a real randomized experiment.

**Priority:** Medium

**Evidence strength:** Simulation only

**Source:** Q162, Q163

### 10. Are the statistical models ready for operational use?

**Evidence:** Heteroskedasticity, influential observations and functional-form concerns were identified.

**Conclusion:** The models are useful for exploratory explanation, but predictive deployment is not validated.

**Recommendation:** Use robust inference, temporal validation, improved specifications and model monitoring.

**Priority:** High

**Evidence strength:** Diagnostic evidence

**Source:** Q159, Q160, Q161

## Statistical Limitations

- Historical observational associations do not establish causality.
- Repeated observations can create customer, order and seller dependence.
- Actual payment types require recovery from the original payment records.
- Review submission timestamps are required to verify landmark eligibility.
- The retention cohort excludes deliveries completed after the landmark.
- Regression performance is measured in-sample.
- Freight regression exhibits heteroskedasticity and sensitivity to influential observations.
- Practical significance thresholds are analyst-defined screening conventions.
- A/B experiment outcomes and financial assumptions are simulated.
- Multiple-testing corrections apply to their specified test families, not automatically to the entire project.

## Final Conclusion

Delivery performance and order complexity are important observational correlates of customer dissatisfaction. Multivariable regression improves the explanation of freight charges. However, customer retention benefits and discount campaign profitability require further controlled experimentation.

The payment-type correction, review timestamp recovery and predictive validation remain outstanding.

No actual experimental rollout is authorized.