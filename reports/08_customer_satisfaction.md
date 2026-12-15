# Phase 8 — Customer Satisfaction Analysis

[Project README](../README.md) | [Analysis Notebook](../notebooks/08_customer_satisfaction.ipynb)

## 1. Objective

Analyze customer satisfaction, review behavior, customer complaints, delivery reliability, product category performance, seller service quality and regional customer experience.

This phase addresses business questions Q106–Q120 and introduces basic Natural Language Processing (NLP).

## 2. Executive Summary

| KPI | Result |
|---|---:|
| Original review records | 99,224 |
| Unique reviewed orders | 98,673 |
| Average review score | 4.09/5 |
| Median review score | 5/5 |
| Customer Satisfaction Score (CSAT) | 77.07% |
| Dissatisfaction rate | 14.69% |
| Review coverage | 99.23% |
| Written feedback rate | 43.02% |
| On-time delivery satisfaction | 82.66% |
| Late delivery satisfaction | 26.70% |

## 3. Datasets

- `olist_order_reviews_dataset.csv`
- `olist_orders_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`

## 4. Dataset Inspection and Preparation — Q106–Q107

| Metric | Result |
|---|---:|
| Dataset rows | 99,224 |
| Dataset columns | 7 |
| Unique review IDs | 98,410 |
| Unique order IDs | 98,673 |
| Complete duplicates | 0 |
| Duplicate review ID occurrences | 814 |
| Duplicate order ID occurrences | 551 |
| Invalid review scores | 0 |
| Missing comment titles | 88.34% |
| Missing comment messages | 58.70% |

A review ID is not necessarily a unique primary key because some review IDs are associated with multiple orders.

### Review Consolidation

| Metric | Result |
|---|---:|
| Orders with exactly one review | 98,126 |
| Orders with multiple reviews | 547 |
| Orders with conflicting scores | 202 |
| Maximum reviews per order | 3 |
| Review IDs associated with multiple orders | 789 |

Three consolidation approaches were compared:

| Method | Average Score |
|---|---:|
| Average score per order | 4.086793 |
| First answered review | 4.087217 |
| Latest answered review | 4.086386 |

The latest answered review was selected as the representative review for each order.

The consolidated dataset contains 98,673 records with no duplicate order IDs. The original review records were preserved.

## 5. Customer Satisfaction Measurement — Q108–Q109

### Review Score Distribution

| Score | Review Records | Percentage |
|---|---:|---:|
| 5 | 57,328 | 57.78% |
| 4 | 19,142 | 19.29% |
| 3 | 8,179 | 8.24% |
| 2 | 3,151 | 3.18% |
| 1 | 11,424 | 11.51% |

The average review score is approximately 4.09, with a median of 5 and a standard deviation of 1.35.

### Order-Level Satisfaction Classification

| Classification | Reviewed Orders | Percentage |
|---|---:|---:|
| Satisfied | 76,046 | 77.07% |
| Neutral | 8,133 | 8.24% |
| Dissatisfied | 14,494 | 14.69% |

Scores of 4–5 were classified as satisfied, score 3 as neutral, and scores of 1–2 as dissatisfied.

The marketplace has approximately 5.25 satisfied reviews for every dissatisfied review.

These satisfaction thresholds are analytical choices and should not be confused with Net Promoter Score.

## 6. Customer Satisfaction Over Time — Q110

Monthly customer satisfaction was analyzed using review answer timestamps.

| Month | Satisfaction | Dissatisfaction |
|---|---:|---:|
| January 2017 | 84.34% | 8.08% |
| December 2017 | 73.60% | 18.04% |
| March 2018 | 68.34% | 22.35% |
| April 2018 | 71.61% | 20.00% |
| July 2018 | 82.66% | 10.27% |

March and April 2018 require particular investigation because of their relatively high review volumes and low satisfaction rates.

The observed correlation between monthly order volume and customer satisfaction was -0.473.

However, orders were grouped by purchase month while reviews were grouped by answer month. A consistent purchase-cohort analysis would provide a stronger comparison.

## 7. Written Feedback Analysis — Q111–Q112

### Comment Availability

| Metric | Result |
|---|---:|
| Reviews containing titles | 11,566 |
| Reviews containing messages | 40,950 |
| Reviews containing both | 9,829 |
| Reviews containing neither | 56,537 |
| Reviews containing written feedback | 42,687 |
| Empty or whitespace-only comments | 29 |

### Written Feedback by Review Score

| Score | Comment Rate | Average Words |
|---|---:|---:|
| 1 | 77.28% | 17.86 |
| 2 | 68.71% | 17.51 |
| 3 | 44.54% | 14.77 |
| 4 | 32.78% | 10.55 |
| 5 | 37.98% | 8.48 |

Dissatisfied reviewers are approximately 2.06 times more likely to provide written feedback than satisfied reviewers.

### Comment Length Statistics

| Metric | Result |
|---|---:|
| Average characters | 69.04 |
| Median characters | 53 |
| Maximum characters | 229 |
| Average words | 11.72 |
| Median words | 9 |
| Maximum words | 48 |

| Relationship | Pearson | Spearman |
|---|---:|---:|
| Review score and character count | -0.381 | -0.346 |
| Review score and word count | -0.406 | -0.380 |

Dissatisfied customers tend to provide longer and more detailed feedback.

Missing written comments were not treated as invalid reviews.

## 8. Natural Language Processing — Q113

Portuguese review comments were processed using:

- Lowercase normalization.
- Regular expressions.
- Unicode-aware tokenization.
- Punctuation removal.
- Portuguese stopword removal.
- Negation preservation.
- Word frequency analysis.
- Bigram extraction.
- Python Counter.

### Common Negative Review Phrases

| Portuguese Phrase | English Meaning | Frequency |
|---|---|---:|
| não recebi | Did not receive | 1,738 |
| produto não | Product did not... | 781 |
| ainda não | Not yet | 771 |
| não chegou | Did not arrive | 529 |
| até agora | Until now | 427 |
| não recomendo | Do not recommend | 406 |

### Common Positive Review Phrases

| Portuguese Phrase | English Meaning | Frequency |
|---|---|---:|
| chegou antes | Arrived early | 1,308 |
| super recomendo | Highly recommend | 1,268 |
| produto chegou | Product arrived | 1,234 |
| bem antes | Well before | 936 |
| produto entregue | Product delivered | 782 |
| entrega rápida | Fast delivery | 706 |

Delivery reliability appears prominently in both positive and negative feedback.

Phrase frequencies represent occurrences rather than unique customers or independently verified complaints.

Future improvements include spelling normalization, complaint classification and normalized keyword frequencies.

## 9. Delivery Duration and Customer Satisfaction — Q114

| Delivery Duration | Average Score | Satisfaction |
|---|---:|---:|
| 0–3 days | 4.48 | 87.85% |
| 3–7 days | 4.40 | 85.87% |
| 7–14 days | 4.31 | 83.41% |
| 14–21 days | 4.14 | 78.42% |
| 21–30 days | 3.61 | 62.93% |
| Above 30 days | 2.25 | 26.32% |

| Correlation | Result |
|---|---:|
| Pearson | -0.334 |
| Spearman | -0.235 |

Longer delivery durations are associated with lower customer satisfaction.

Delivery duration exceeding 21 days represents a particularly important operational concern.

## 10. Late Delivery Analysis — Q115

| Metric | On Time or Early | Late |
|---|---:|---:|
| Eligible reviewed orders | 89,443 | 6,381 |
| Average review score | 4.29 | 2.27 |
| Median review score | 5 | 1 |
| Satisfaction | 82.66% | 26.70% |
| Dissatisfaction | 9.27% | 62.42% |
| One-star review rate | 6.62% | 53.77% |

Late deliveries are associated with a 55.96 percentage-point reduction in customer satisfaction.

### Delay Severity

| Delivery Performance | Satisfaction |
|---|---:|
| Early | 82.79% |
| Delivered on estimated date | 73.67% |
| 1–3 days late | 53.19% |
| 4–7 days late | 22.48% |
| 8–14 days late | 11.00% |
| More than 14 days late | 12.51% |

Delivery reliability represents one of the strongest evidence-backed opportunities for improving customer experience.

These relationships are observational and do not establish causation.

## 11. Order Status and Satisfaction — Q116

| Order Status | Reviewed Orders | Average Score | Dissatisfaction |
|---|---:|---:|---:|
| Delivered | 95,832 | 4.16 | 12.81% |
| Shipped | 1,032 | 2.00 | 69.57% |
| Canceled | 605 | 1.80 | 76.86% |
| Invoiced | 309 | 1.63 | 82.85% |
| Unavailable | 595 | 1.53 | 84.87% |
| Processing | 295 | 1.26 | 92.88% |

Orders with incomplete or unsuccessful fulfillment have substantially lower satisfaction.

Orders without reviews were excluded from satisfaction denominators.

## 12. Product Category Satisfaction — Q117

A minimum threshold of 100 reviewed orders was applied when ranking product categories.

### Lowest-Rated Categories

| Category | Reviewed Orders | Average Score |
|---|---:|---:|
| Office furniture | 1,263 | 3.62 |
| Men's fashion | 111 | 3.70 |
| Audio | 347 | 3.84 |
| Construction safety tools | 166 | 3.85 |
| Home comfort | 395 | 3.86 |

### Categories with the Most Dissatisfied Orders

| Category | Dissatisfied Orders |
|---|---:|
| Bed, table and bath | 1,561 |
| Health and beauty | 1,114 |
| Computer accessories | 1,070 |
| Furniture and decoration | 1,067 |
| Sports and leisure | 998 |

Category prioritization should consider dissatisfaction rates, affected order counts and commercial importance.

Duplicate order-category combinations were removed to prevent inflated review counts.

Order-level reviews cannot automatically identify which individual product caused dissatisfaction.

## 13. Seller Service Quality — Q118

Seller-level performance was evaluated using associated reviewed orders, customer satisfaction, late-delivery rates, merchandise value and product variety.

A minimum threshold of 30 reviewed orders was used for seller comparisons.

| Relationship with Average Seller Rating | Pearson |
|---|---:|
| Late-delivery rate | -0.529 |
| Merchandise value | -0.030 |
| Units sold | -0.071 |
| Product variety | -0.076 |

Delivery reliability has a stronger association with seller ratings than commercial volume.

### Sellers Associated with the Most Dissatisfied Orders

| Seller ID Prefix | Dissatisfied Orders |
|---|---:|
| 4a3ca931 | 342 |
| 6560211a | 319 |
| cc419e06 | 256 |
| 7c67e144 | 251 |
| 1f50f920 | 198 |

Seller assistance and operational investigation should precede penalties.

Individual sellers should not automatically be held responsible for carrier failures or negative reviews associated with multi-seller orders.

## 14. Regional Customer Satisfaction — Q119

| State | Average Score | Dissatisfaction | Late Delivery |
|---|---:|---:|---:|
| Alagoas | 3.76 | 23.90% | 21.41% |
| Maranhão | 3.76 | 21.83% | 17.43% |
| Sergipe | 3.81 | 21.78% | 15.22% |
| Pará | 3.85 | 19.54% | 11.21% |
| Bahia | 3.86 | 18.89% | 12.16% |

The correlation between regional late-delivery rates and average review scores is -0.884 across eligible states.

This regional association supports further logistics investigation but cannot be interpreted as an individual-level causal relationship.

## 15. Final Dataset Reconciliation

| Metric | Before Integration | After Integration | Status |
|---|---:|---:|---|
| Order records | 99,441 | 99,441 | Passed |
| Unique orders | 99,441 | 99,441 | Passed |
| Order-item records | 112,650 | 112,650 | Passed |
| Unique order-item keys | 112,650 | 112,650 | Passed |
| Merchandise value | R$13,591,643.70 | R$13,591,643.70 | Passed |
| Freight value | R$2,251,909.54 | R$2,251,909.54 | Passed |

Additional verification:

- Orders with reviews: 98,673.
- Orders without reviews: 768.
- Review coverage: 99.23%.
- Unmatched review records: 0.
- Duplicate order IDs: 0.
- Duplicate order-item keys: 0.
- Invalid satisfaction classifications: 0.

All six reconciliation checks passed in the saved notebook outputs.

## 16. Business Recommendations — Q120

1. Implement automated late-delivery monitoring and proactive customer communication.
2. Introduce seller performance dashboards and operational assistance.
3. Use NLP to classify recurring customer complaints.
4. Prioritize product categories associated with high complaint volumes.
5. Investigate regional logistics problems and alternative carrier partnerships.

### Proposed Budget Allocation

| Initiative | Allocation |
|---|---:|
| Delivery monitoring | 35% |
| Seller assistance | 20% |
| Complaint analysis using NLP | 10% |
| Product category investigations | 15% |
| Regional logistics | 20% |

### Proposed Performance Targets

| KPI | Historical Baseline | Proposed Target |
|---|---:|---:|
| CSAT | 77.07% | At least 85% |
| Average rating | 4.09 | At least 4.30 |
| Dissatisfaction rate | 14.69% | At most 10% |
| Late-delivery rate | 6.77% | At most 3% |
| Review coverage | 99.23% | At least 99% |

These targets and allocations are proposed management objectives rather than financially validated optima.

## 17. Limitations

- Historical correlations do not establish causation.
- Written feedback may not represent all customers equally.
- Keyword frequencies do not capture complete comment sentiment.
- Order-level reviews cannot reliably identify individual product or seller responsibility.
- Carrier information, returns, refunds and customer service records are unavailable.
- Monthly order and review comparisons require consistent purchase cohorts.
- Minimum sample-size thresholds are exploratory analytical decisions.

## 18. Technologies and Techniques

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Regular expressions
- Python Counter
- Natural Language Processing
- Multi-dataset integration
- Pearson and Spearman correlation
- Customer satisfaction metrics
- Financial reconciliation

## 19. Conclusion

The marketplace demonstrates generally positive customer satisfaction, but delivery reliability is strongly associated with negative customer experiences.

Improvement efforts should prioritize proactive delivery monitoring, seller support, customer complaint analysis and targeted operational interventions.

Recommendations should be evaluated through controlled pilot programs and financial feasibility studies.

## 20. Phase Status

| Metric | Status |
|---|---|
| Question range | Q106–Q120 |
| Questions completed | 15/15 |
| Phase completion | 100% |
| Overall project completion at phase closure | 120/200 — 60% |
| Status | Completed |

**Next phase:** Phase 9 — Advanced Multi-Dataset Analysis.