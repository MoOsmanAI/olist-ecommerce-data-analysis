# Phase 9 — Advanced Multi-Dataset Analysis

[Project README](../README.md) | [Analysis Notebook](../notebooks/09_multi_dataset_analysis.ipynb)

## 1. Objective

Integrate all nine Olist datasets to evaluate marketplace performance, customer purchasing behavior, historical customer lifetime value, customer segmentation, retention, financial reconciliation, product portfolios and geographical supply-demand imbalances.

This phase addresses business questions Q121–Q145 and establishes the analytical foundation for statistical analysis and machine learning.

## 2. Executive Summary

The following commercial KPIs are based on delivered orders unless otherwise specified.

| KPI | Result |
|---|---:|
| Original datasets integrated | 9 |
| Total original orders | 99,441 |
| Delivered orders | 96,478 |
| Delivered merchandise value | R$13,221,498.11 |
| Recorded payments for delivered orders | R$15,422,461.77 |
| Freight charges for delivered orders | R$2,198,275.64 |
| Average merchandise value per delivered order | R$137.04 |
| Customers with delivered orders | 93,358 |
| Active sellers associated with delivered orders | 2,970 |
| Delivered units | 110,197 |
| Unique products sold through delivered orders | 32,216 |
| Repeat customer rate | 3.00% |
| Average historical customer value | R$141.62 |
| Delivered-order satisfaction | 78.93% |
| Average delivery duration | 12.56 days |
| Late-delivery rate | 6.77% |

## 3. Datasets

All nine original Olist CSV files were used:

1. `olist_customers_dataset.csv`
2. `olist_orders_dataset.csv`
3. `olist_products_dataset.csv`
4. `olist_order_items_dataset.csv`
5. `olist_order_payments_dataset.csv`
6. `olist_sellers_dataset.csv`
7. `olist_geolocation_dataset.csv`
8. `olist_order_reviews_dataset.csv`
9. `product_category_name_translation.csv`

## 4. Product Category Translation — Q121

| Metric | Result |
|---|---:|
| Translation records | 71 |
| Columns | 2 |
| Unique Portuguese categories | 71 |
| Unique English categories | 71 |
| Missing translation-table values | 0 |
| Duplicate translation keys | 0 |
| Recorded categories without translations | 2 |
| Products without English category names | 623 |

Portuguese category names were merged with their English translations.

The 623 products without English category names include products with missing original category information and products belonging to untranslated categories.

## 5. Dataset Relationship Architecture — Q122

The integration uses separate analytical datasets to maintain appropriate granularity and prevent accidental duplication.

| Dataset | Analytical Grain | Identifier |
|---|---|---|
| Customers | Customer record associated with an order | customer_id |
| Orders | Individual order | order_id |
| Products | Individual product | product_id |
| Order items | Individual order item | order_id and order_item_id |
| Payments | Individual payment record | order_id and payment_sequential |
| Sellers | Individual seller | seller_id |
| Geolocation | Recorded geographical observation | No unique raw postal-prefix key |
| Reviews | Individual review record | Review ID is not independently unique |
| Translation | Product category translation | product_category_name |

### Main Relationships

| Relationship | Cardinality |
|---|---|
| Customers to orders using customer_id | One-to-one in the observed data |
| Unique customer to orders | One-to-many |
| Orders to order items | One-to-many |
| Orders to payments | One-to-many |
| Orders to reviews | One-to-many |
| Products to order items | One-to-many |
| Sellers to order items | One-to-many |
| Category translation to products | One-to-many |
| Consolidated postal prefixes to customers | One-to-many |
| Consolidated postal prefixes to sellers | One-to-many |

Payments and order items must be aggregated independently before joining them at the order level.

Directly merging both raw datasets could create many-to-many relationships and artificially multiply recorded financial values.

Geolocation records were consolidated by postal prefix, while review records were consolidated by order ID.

## 6. Master Dataset Construction — Q123–Q124

### Order-Level Master Dataset

DataFrame: `order_master`

- Rows: 99,441.
- Columns: 32.
- Grain: one row per order.

The dataset combines customer identity, geographical information, commercial values, product counts, payment information, seller counts, delivery performance and representative review scores.

Orders without payments, items or reviews were preserved.

### Item-Level Master Dataset

DataFrame: `item_master`

- Rows: 112,650.
- Columns: 35.
- Grain: one row per order item.

The dataset includes product categories, seller information, product physical characteristics, freight charges, shipping distance, delivery performance and representative review scores.

Order-level financial values must not be summed repeatedly across individual order-item records.

## 7. Master Dataset Validation — Q125

| Metric | Original | Integrated | Status |
|---|---:|---:|---|
| Unique orders | 99,441 | 99,441 | Passed |
| Order-item records | 112,650 | 112,650 | Passed |
| Unique order-item keys | 112,650 | 112,650 | Passed |
| Unique customers | 96,096 | 96,096 | Passed |
| Merchandise value | R$13,591,643.70 | R$13,591,643.70 | Passed |
| Freight value | R$2,251,909.54 | R$2,251,909.54 | Passed |
| Recorded payments | R$16,008,872.12 | R$16,008,872.12 | Passed |

All seven recorded reconciliation checks passed.

### Missing Order-Level Information

| Metric | Missing Records |
|---|---:|
| Actual delivery timestamp | 2,965 |
| Delivery duration | 2,965 |
| Shipping distance | 1,264 |
| Merchandise value | 775 |
| Review score | 768 |
| Recorded payment | 1 |

Missing information was retained where appropriate rather than automatically replacing unknown values with zero.

Explicit item-master financial reconciliation can provide additional verification.

## 8. Order-Level Financial Reconciliation — Q126

Recorded payments were compared with merchandise value plus freight charges using a small numerical tolerance.

| Classification | Orders | Total Difference |
|---|---:|---:|
| Reconciled | 98,362 | -R$0.67 |
| Recorded payments above expected value | 264 | R$3,070.14 |
| Recorded payments below expected value | 39 | -R$199.08 |
| Missing order items | 775 | Not applicable |
| Missing payments | 1 | Not applicable |

Approximately 99.69% of orders containing both payment and item records reconciled.

The largest positive and negative discrepancies were identified for further investigation.

Financial differences should not automatically be interpreted as fraud, overcharging or financial losses because refund, discount and settlement information is unavailable.

## 9. Financial Performance by Order Status — Q127

| Order Status | Orders | Merchandise Value | Recorded Payments |
|---|---:|---:|---:|
| Delivered | 96,478 | R$13,221,498.11 | R$15,422,461.77 |
| Shipped | 1,107 | R$150,727.44 | R$177,213.96 |
| Canceled | 625 | R$95,235.27 | R$143,255.60 |
| Unavailable | 609 | R$2,007.69 | R$126,479.51 |
| Processing | 301 | R$60,439.22 | R$69,394.11 |
| Invoiced | 314 | R$61,526.37 | R$69,137.99 |
| Approved | 2 | R$209.60 | R$241.08 |
| Created | 5 | R$0.00 | R$688.10 |

Canceled and unavailable orders account for a combined recorded payment value of R$269,735.11.

This amount requires investigation but does not represent confirmed financial losses.

Recorded payments, merchandise value, realized revenue and business profit are distinct financial concepts.

## 10. Product Category Performance — Q128

Product categories were evaluated using:

- Unique products sold.
- Units sold.
- Unique orders.
- Unique sellers.
- Merchandise value.
- Average item price.
- Freight charges.
- Freight-to-merchandise ratios.
- Customer satisfaction.
- Average review scores.
- Late-delivery rates.

### Leading Categories by Delivered Merchandise Value

| Category | Merchandise Value |
|---|---:|
| Health and beauty | R$1,233,131.72 |
| Watches and gifts | R$1,166,176.98 |
| Bed, table and bath | R$1,023,434.76 |
| Sports and leisure | R$954,852.55 |
| Computer accessories | R$888,724.61 |
| Furniture and decoration | R$711,927.69 |
| Housewares | R$615,628.69 |
| Cool stuff | R$610,204.10 |
| Automotive | R$578,966.65 |
| Toys | R$471,286.48 |

Commercial success should be evaluated alongside customer experience and operational performance.

## 11. Product Category Portfolio Analysis — Q129

Categories were classified using merchandise value and customer satisfaction.

### Classification Thresholds

- Median category merchandise value: R$58,008.45.
- Median category satisfaction: 79.67%.

| Portfolio | Categories | Merchandise Value | Value Share | Average CSAT |
|---|---:|---:|---:|---:|
| At Risk | 16 | R$6,785,944.90 | 51.33% | 75.65% |
| Stars | 16 | R$5,696,736.66 | 43.09% | 81.62% |
| Growth Potential | 16 | R$329,252.28 | 2.49% | 84.16% |
| Underperformers | 15 | R$393,455.83 | 2.98% | 74.80% |
| Insufficient Reviews | 11 | R$16,108.44 | 0.12% | 76.40% |

### Preliminary Portfolio Strategies

| Portfolio | Strategy |
|---|---|
| Stars | Protect commercial performance and test expansion |
| At Risk | Prioritize customer experience improvement |
| Growth Potential | Evaluate targeted marketing opportunities |
| Underperformers | Investigate commercial and operational weaknesses |
| Insufficient Reviews | Collect additional evidence |

At-risk categories generate more than half of delivered merchandise value, making their customer experience an important strategic concern.

## 12. Market Basket Analysis — Q130

| Metric | Result |
|---|---:|
| Orders with multiple distinct products | 3,197 |
| Orders with multiple distinct categories | 723 |
| Most frequent product pair | 34 orders |
| Most frequent category pair | 70 orders |

Support, confidence and lift were calculated to identify potential cross-selling opportunities.

### Frequent Category Combinations

| Category A | Category B | Joint Orders | Lift |
|---|---|---:|---:|
| Bed, table and bath | Furniture and decoration | 70 | 0.114 |
| Bed, table and bath | Home comfort | 43 | 1.126 |
| Furniture and decoration | Housewares | 24 | 0.063 |
| Bed, table and bath | Housewares | 20 | 0.036 |
| Baby | Toys | 19 | 0.169 |

### Potential Cross-Selling Opportunity

Bed, table and bath and home comfort:

- Joint purchases: 43.
- Support: 0.045%.
- Confidence from bed, table and bath to home comfort: 0.464%.
- Reverse confidence: 10.969%.
- Lift: 1.126.

This combination demonstrates a modest positive association.

Most category combinations occur less frequently than expected under independence. The available evidence is insufficient to justify a recommendation system based exclusively on market basket analysis.

## 13. Customer-Level Master Dataset — Q131

DataFrame: `customer_master`

Customer behavior was aggregated using `customer_unique_id` rather than individual order-associated customer IDs.

The historical commercial population was restricted to delivered orders.

The dataset includes:

- Total eligible orders.
- Delivered orders.
- Historical merchandise value.
- Recorded payments.
- Purchased units.
- Distinct products and categories.
- First and last purchase dates.
- Average order value.
- Average review score.
- Late-delivery rate.
- Observed customer lifetime.

The customer master dataset contains 93,358 customers with delivered orders.

## 14. Customer Spending Distribution — Q132

| Metric | Result |
|---|---:|
| Average customer spending | R$141.62 |
| Median customer spending | R$89.73 |
| Minimum customer spending | R$0.85 |
| Maximum customer spending | R$13,440.00 |
| Standard deviation | R$215.69 |
| First quartile | R$47.65 |
| Third quartile | R$154.74 |
| Skewness | 9.75 |

### Customer Spending Concentration

| Customer Group | Merchandise Value Share |
|---|---:|
| Top 1% | 11.47% |
| Top 5% | 29.13% |
| Top 10% | 41.10% |
| Top 20% | 56.62% |

Customer spending is strongly right-skewed.

The customer population does not follow a strict 80/20 Pareto distribution because the top 20% generate approximately 56.62% of historical merchandise value.

## 15. Historical Customer Lifetime Value — Q133

Historical customer lifetime value was estimated as the cumulative merchandise value associated with each customer's delivered orders.

| Metric | Result |
|---|---:|
| Eligible customers | 93,358 |
| Total historical merchandise value | R$13,221,498.11 |
| Average historical customer value | R$141.62 |
| Median historical customer value | R$89.73 |
| Maximum historical customer value | R$13,440.00 |

Historical customer value was compared across geographical regions, first purchased categories, first payment methods, repeat purchase status, satisfaction and delivery experience.

This metric represents observed historical spending rather than predicted future customer lifetime value or customer profitability.

## 16. RFM Customer Segmentation — Q134–Q135

RFM segmentation was implemented using:

- Recency: days since the latest eligible purchase.
- Frequency: number of delivered orders.
- Monetary value: total delivered merchandise value.

Historical reference date: August 29, 2018.

Frequency scoring was adjusted because the majority of customers made only one purchase, producing repeated quantile boundaries.

Frequency values were capped at a score of five.

### RFM Segmentation Results

| Segment | Customers | Customer Share | Merchandise Share |
|---|---:|---:|---:|
| Potential Loyalists | 21,658 | 23.20% | 34.03% |
| At Risk | 14,705 | 15.75% | 30.70% |
| High-Value Customers | 6,887 | 7.38% | 13.05% |
| Other Customers | 18,604 | 19.93% | 9.70% |
| Hibernating Customers | 15,240 | 16.32% | 4.61% |
| New Customers | 14,460 | 15.49% | 4.30% |
| Champions | 931 | 1.00% | 2.31% |
| Loyal Customers | 873 | 0.94% | 1.32% |

Potential loyalists and at-risk customers together generate 64.73% of historical merchandise value.

### Preliminary Marketing Strategies

| Segment | Strategy |
|---|---|
| Champions | Loyalty rewards and personalized offers |
| Loyal Customers | Retention incentives |
| Potential Loyalists | Second-purchase campaigns |
| At Risk | Targeted reactivation campaigns |
| High-Value Customers | Personalized product recommendations |
| New Customers | Welcome campaigns |
| Hibernating Customers | Low-cost reactivation experiments |
| Other Customers | General engagement campaigns |

RFM segmentation is a rule-based descriptive technique rather than a verified prediction of future customer behavior.

## 17. Repeat Customer Analysis — Q136

| Metric | Single Purchase | Repeat Purchase |
|---|---:|---:|
| Customers | 90,557 | 2,801 |
| Customer share | 97.00% | 3.00% |
| Merchandise value | R$12,493,089.36 | R$728,408.75 |
| Merchandise share | 94.49% | 5.51% |
| Average customer spending | R$137.96 | R$260.05 |
| Average order value | R$137.96 | R$123.02 |
| Average review score | 4.15 | 4.22 |
| Late-delivery rate | 6.84% | 5.73% |

Repeat customers generate approximately 1.88 times more historical merchandise value per customer.

However, the observed repeat purchase rate is influenced by the limited historical observation period.

## 18. Time Between Purchases — Q137

| Metric | Result |
|---|---:|
| Average interval | 79.15 days |
| Median interval | 29.46 days |
| Minimum interval | 0 days |
| Maximum interval | 608.98 days |
| Standard deviation | 107.30 days |
| Same-day purchase intervals | 890 |
| Customers with same-day purchases | 854 |

### Second-Purchase Timing

| Period | Repeat Customers Making Their Second Purchase |
|---|---:|
| Within 7 days | 36.24% |
| Within 30 days | 50.41% |
| Within 60 days | 60.94% |
| Within 90 days | 68.08% |
| Within 180 days | 82.68% |

These percentages are conditional on customers who made a second observed purchase.

Same-day purchases should be investigated separately because they may not represent long-term customer retention.

## 19. Cohort Retention Analysis — Q138

Customers were grouped according to the month of their first eligible purchase.

The cohort retention matrix was constructed using:

1. First purchase month.
2. Subsequent purchase month.
3. Months elapsed since the first purchase.
4. Unique active customers.
5. Original cohort population.
6. Monthly retention percentages.

Unobservable future periods were preserved as missing values rather than incorrectly classified as zero retention.

The final incomplete calendar month was excluded.

Month-zero retention was verified to equal 100%.

The analysis demonstrates relatively low subsequent purchasing activity across customer cohorts.

## 20. First Purchase Experience and Retention — Q139

A 30-day landmark methodology and subsequent 90-day observation window were used to reduce temporal data leakage.

| First Purchase Experience | Eligible Customers | Subsequent Repeat Rate |
|---|---:|---:|
| Satisfied | 49,706 | 0.90% |
| Neutral | 5,294 | 0.76% |
| Dissatisfied | 7,528 | 0.76% |
| Delivered on time | 61,675 | 0.87% |
| Delivered late | 2,003 | 0.70% |

Satisfied customers and customers receiving on-time deliveries demonstrate slightly higher subsequent repeat purchase rates.

However, the observed differences are small.

Hypothesis testing and confidence intervals are required before drawing stronger conclusions about these relationships.

## 21. Payment Behavior and Retention — Q140

### First Payment Method

| Payment Method | Customers | 90-Day Repeat Rate |
|---|---:|---:|
| Voucher | 1,172 | 3.07% |
| Credit card | 56,270 | 2.27% |
| Boleto | 15,296 | 2.24% |
| Debit card | 778 | 2.19% |
| Multiple methods | 1,743 | 2.18% |

### Installment Behavior

| Metric | Single Installment | Multiple Installments |
|---|---:|---:|
| Customers | 36,311 | 38,946 |
| 90-day repeat rate | 2.09% | 2.45% |
| Average 90-day spending | R$102.87 | R$175.22 |
| Average first-order value | R$100.17 | R$171.91 |
| Average review score | 4.15 | 4.09 |

Customers using multiple installments have higher observed spending and a slightly higher repeat purchase rate.

Product category, merchandise value and customer payment preferences may confound these relationships.

The results do not establish that offering additional installments causes higher customer spending or retention.

## 22. Regional Supply and Demand Analysis — Q141

Seller population, customer population and interstate merchandise flows were compared across Brazilian states.

The supply-demand index was calculated by dividing seller population share by customer population share.

### Potential Seller Recruitment Regions

| State | Sellers | Customers | Supply-Demand Index | Interstate Dependency |
|---|---:|---:|---:|---:|
| Pará | 1 | 922 | 0.03 | 100.00% |
| Mato Grosso | 4 | 855 | 0.14 | 99.57% |
| Pernambuco | 9 | 1,548 | 0.18 | 98.83% |
| Bahia | 19 | 3,158 | 0.18 | 94.38% |
| Ceará | 13 | 1,257 | 0.31 | 98.99% |
| Espírito Santo | 23 | 1,927 | 0.36 | 99.58% |
| Rio de Janeiro | 171 | 11,913 | 0.43 | 89.58% |

### Leading Interstate Merchandise Exporters

| State | Interstate Merchandise Value |
|---|---:|
| São Paulo | R$4,986,904.17 |
| Paraná | R$1,129,167.93 |
| Minas Gerais | R$799,498.51 |
| Rio de Janeiro | R$637,327.00 |
| Santa Catarina | R$567,437.74 |

Regional seller recruitment opportunities should be evaluated using customer demand, category availability, seller capacity and logistics costs.

The current supply-demand index compares all recorded sellers against customers with delivered orders. An additional analysis using consistent eligibility criteria would strengthen the comparison.

## 23. Commercial Concentration Analysis — Q142

| Business Level | Top 1% | Top 5% | Top 10% | Top 20% |
|---|---:|---:|---:|---:|
| Customers | 11.47% | 29.13% | 41.10% | 56.62% |
| Products | 24.49% | 47.83% | 60.85% | 74.82% |
| Sellers | 25.92% | 53.06% | 67.11% | 82.29% |
| Categories | 9.33% | 33.11% | 54.49% | 76.34% |

### Herfindahl-Hirschman Index

| Business Level | HHI |
|---|---:|
| Customers | 0.000036 |
| Products | 0.000373 |
| Sellers | 0.003631 |
| Categories | 0.048948 |

Lorenz curves were constructed to visualize commercial concentration.

The seller population demonstrates an approximate 80/20 Pareto distribution, with the top 20% of sellers generating 82.29% of delivered merchandise value.

Raw HHI comparisons should account for differences in the number of entities.

These indices measure concentration within the observed marketplace, not concentration across the entire Brazilian e-commerce industry.

## 24. Multi-Dimensional Business Segmentation — Q143

Delivered orders were classified using merchandise value and customer satisfaction.

The median merchandise value of approximately R$86.58 was selected as the commercial segmentation threshold.

| Segment | Orders | Merchandise Value | Value Share |
|---|---:|---:|---:|
| High Value - Satisfied | 37,264 | R$8,373,200.79 | 63.33% |
| Low Value - Satisfied | 38,379 | R$1,765,343.95 | 13.35% |
| High Value - Dissatisfied | 6,762 | R$1,701,857.43 | 12.87% |
| High Value - Neutral | 3,861 | R$824,306.26 | 6.23% |
| Low Value - Dissatisfied | 5,511 | R$260,424.24 | 1.97% |
| Low Value - Neutral | 4,055 | R$184,860.96 | 1.40% |
| High Value - Missing Review | 352 | R$97,111.00 | 0.73% |
| Low Value - Missing Review | 294 | R$14,393.48 | 0.11% |

Total merchandise value associated with dissatisfied delivered orders: R$1,962,281.67.

This represents approximately 14.84% of delivered merchandise value.

High-value dissatisfied orders deserve particular operational investigation because of their commercial significance.

However, merchandise value associated with dissatisfaction must not be interpreted as confirmed lost revenue.

## 25. Comprehensive Business KPI Dashboard — Q144

The consolidated dashboard contains 20 commercial, customer and operational KPIs.

| KPI | Result |
|---|---:|
| Total delivered merchandise value | R$13,221,498.11 |
| Total delivered freight value | R$2,198,275.64 |
| Recorded payments for delivered orders | R$15,422,461.77 |
| Average order value | R$137.04 |
| Delivered orders | 96,478 |
| Delivered units | 110,197 |
| Active sellers | 2,970 |
| Unique products sold | 32,216 |
| Category concentration HHI | 0.048948 |
| Seller concentration HHI | 0.003631 |
| Unique customers | 93,358 |
| Repeat customer rate | 3.00% |
| Average historical customer value | R$141.62 |
| Customer satisfaction | 78.93% |
| Average review score | 4.16/5 |
| Average delivery duration | 12.56 days |
| Late-delivery rate | 6.77% |
| Average estimated order shipping distance | 600.69 km |
| Interstate shipping rate | 63.82% |
| Review coverage | 99.33% |

Dashboard visualizations include:

- Monthly commercial performance.
- Customer spending distribution.
- RFM customer segmentation.
- Cohort retention.
- Product category performance.
- Regional commercial performance.

The dashboard uses a delivered-order analytical population, with individual KPIs calculated according to their eligible records.

Its values should not be directly compared with earlier all-order metrics without considering these population differences.

## 26. Preliminary Business Recommendations

The following preliminary recommendations arise from Q121–Q144:

1. Protect commercially important sellers and reduce excessive seller dependency.
2. Test customer retention campaigns for potential loyalists.
3. Investigate reactivation opportunities among at-risk customers.
4. Improve customer experience in commercially significant at-risk product categories.
5. Investigate financial discrepancies and payments associated with unsuccessful orders.
6. Evaluate regional seller recruitment opportunities.
7. Introduce targeted recovery strategies for high-value dissatisfied orders.
8. Conduct controlled cross-selling experiments.
9. Maintain consolidated commercial and operational dashboards.
10. Apply statistical hypothesis testing before making causal or large-scale investment decisions.

The final business assessment for Q145 remains pending.

## 27. Limitations

- The dataset contains historical marketplace transactions and does not establish current market conditions.
- Recorded payments and merchandise values do not represent actual profit.
- Refund, settlement, operating cost and profit margin information is unavailable.
- Historical customer value is not predicted future lifetime value.
- Repeat purchase estimates are affected by the observation window.
- RFM segments depend on rule-based analytical choices.
- Association rules are limited by sparse multi-category purchases.
- Correlations do not establish causal relationships.
- Geographical distances are approximations.
- Regional seller and customer eligibility criteria require further alignment.
- Order-level reviews cannot identify individual seller or product responsibility with certainty.
- Formal statistical significance testing remains necessary.

## 28. Technologies and Techniques

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Relational data modeling
- Multi-dataset integration
- Cardinality validation
- Financial reconciliation
- Market basket analysis
- Support, confidence and lift
- Historical customer lifetime value
- RFM segmentation
- Cohort retention analysis
- Observation-window management
- Temporal data leakage prevention
- Herfindahl-Hirschman Index
- Lorenz curves
- Multi-dimensional business segmentation
- KPI dashboard development

## 29. Conclusion

The integration of all nine Olist datasets provides a comprehensive view of marketplace commercial performance, customer behavior and operational risks.

The analysis identifies low observed customer retention, significant seller concentration, commercially important categories with below-threshold satisfaction, geographical supply-demand imbalances and substantial merchandise value associated with dissatisfied customers.

The integrated analytical datasets establish the foundation for subsequent inferential statistical analysis and machine learning.

## 30. Phase Status

| Metric | Status |
|---|---|
| Question range | Q121–Q145 |
| Technical analysis | Q121–Q144 implemented; documentation review pending |
| Original datasets used | 9/9 |
| Final business recommendations | Q145 pending |
| Completed previous phases | 8/12 |
| Project completion after Phase 9 | 145/200 — 72.5% |
| Current phase status | In Progress |

**Next phase after completion:** Phase 10 — Statistical Analysis.