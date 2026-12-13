# Phase 7 - Delivery and Logistics Analysis

## 1. Objective

Analyze shipping distances, geographical coverage, operational delivery stages, regional performance, freight charges and logistics inefficiencies.

## 2. Datasets

- olist_geolocation_dataset.csv
- olist_customers_dataset.csv
- olist_sellers_dataset.csv
- olist_orders_dataset.csv
- olist_order_items_dataset.csv
- olist_products_dataset.csv

Notebook: ../notebooks/07_delivery_and_logistics.ipynb

## 3. Methodology

- Geographical coordinate validation.
- Duplicate removal and postal prefix consolidation.
- Median coordinate estimation.
- Vectorized Haversine distance calculations.
- Validated multi-dataset integration.
- Order-level operational duration analysis.
- Geographical shipping classification.
- Regional and route-level performance analysis.
- Pearson and Spearman correlation analysis.
- Product weight and volume analysis.
- IQR-based anomaly detection.
- Final financial reconciliation.

## 4. Business Questions and Results

### Q91-Q93 - Geographical Data Preparation

| Metric | Result |
|---|---:|
| Original geographical records | 1,000,163 |
| Original columns | 5 |
| Duplicate records | 261,831 |
| Missing values | 0 |
| Mathematically invalid coordinates | 0 |
| Coordinates outside approximate Brazilian boundaries | 31 |
| Original postal prefixes | 19,015 |
| Cleaned geographical records | 738,305 |
| Consolidated postal prefixes | 19,011 |

Median coordinates were selected because they are less sensitive to extreme geographical observations.

Some postal prefixes still contain unusually dispersed coordinates and require further validation.

#### Geographical Matching

| Metric | Customers | Sellers |
|---|---:|---:|
| Original records | 99,441 | 3,095 |
| Successfully matched | 99,162 | 3,088 |
| Unmatched | 279 | 7 |
| Matching percentage | 99.72 percent | 99.77 percent |
| Row multiplication | 0 | 0 |

### Q94-Q95 - Shipping Distance Analysis

Shipping distances were estimated using a vectorized Haversine function with an approximate Earth radius of 6,371 kilometres.

| Metric | Result |
|---|---:|
| Valid item distances | 112,095 |
| Missing distances | 555 |
| Average distance | 596.68 km |
| Median distance | 431.71 km |
| Maximum distance | 3,579.26 km |
| Standard deviation | 588.86 km |
| First quartile | 183.08 km |
| Third quartile | 791.88 km |
| Zero-distance items | 26 |

#### Distance Distribution

| Distance Range | Items | Percentage |
|---|---:|---:|
| 0-50 km | 13,823 | 12.33 percent |
| 50-100 km | 7,156 | 6.38 percent |
| 100-250 km | 10,967 | 9.78 percent |
| 250-500 km | 32,365 | 28.87 percent |
| 500-1000 km | 30,098 | 26.85 percent |
| 1000-2000 km | 11,259 | 10.04 percent |
| Above 2000 km | 6,427 | 5.73 percent |

### Q96 - Local and Interstate Shipping

| Shipping Type | Items | Average Distance | Average Freight |
|---|---:|---:|---:|
| Different state | 71,891 | 849.04 km | R$23.69 |
| Same state, different city | 34,908 | 177.12 km | R$13.89 |
| Same city, different prefix | 5,825 | 14.46 km | R$10.86 |
| Same postal prefix | 26 | 0 km | R$17.89 |

Interstate shipping accounts for approximately 63.82 percent of order items.

### Q97 - Delivery Process Decomposition

| Operational Stage | Average Duration | Median Duration |
|---|---:|---:|
| Payment approval | 0.43 days | 0.01 days |
| Seller preparation | 2.85 days | 1.85 days |
| Transportation | 9.33 days | 7.10 days |

Average total delivery duration is 12.56 days.

Transportation represents approximately 74 percent of the combined average stage durations.

Individual stages have different eligible observation counts. Exact contribution estimates require a common eligible subset.

### Q98 - Distance and Delivery Duration

- Eligible delivered orders: 95,989.
- Pearson correlation: 0.393.
- Spearman correlation: 0.541.

Maximum seller-to-customer distance was used as the representative distance for multi-seller orders.

| Distance Range | Average Delivery | Late Delivery Rate |
|---|---:|---:|
| 0-50 km | 6.17 days | 4.45 percent |
| 50-100 km | 7.17 days | 4.52 percent |
| 100-250 km | 9.40 days | 4.90 percent |
| 250-500 km | 12.23 days | 6.53 percent |
| 500-1000 km | 14.29 days | 7.10 percent |
| 1000-2000 km | 17.93 days | 9.46 percent |
| Above 2000 km | 21.15 days | 12.00 percent |

Longer estimated distances are associated with slower delivery and higher late-delivery rates.

### Q99 - Regional Delivery Performance

| State | Delivered Orders | Late Delivery Rate |
|---|---:|---:|
| AL | 397 | 21.41 percent |
| MA | 717 | 17.43 percent |
| SE | 335 | 15.22 percent |
| PI | 476 | 13.87 percent |
| CE | 1,279 | 13.76 percent |

A minimum sample size of 100 eligible observations was used for regional rankings.

Delivery speed and delivery punctuality are different performance indicators.

### Q100 - Shipping Route Analysis

Total recorded state-to-state routes: 417.

| Seller State | Customer State | Items | Average Freight |
|---|---|---:|---:|
| SP | SP | 36,192 | R$13.20 |
| SP | RJ | 9,688 | R$20.47 |
| SP | MG | 8,703 | R$20.25 |
| SP | RS | 4,194 | R$20.74 |
| SP | PR | 3,667 | R$20.52 |

The SP to AL route recorded a late-delivery rate of 23.83 percent.

The SP to RJ route had 1,152 associated late orders. The SP to SP route had 1,428 associated late orders.

Operational prioritization should consider affected order counts, late-delivery rates and intervention costs.

### Q101 - Freight and Shipping Distance

- Total recorded freight: R$2,251,909.54.
- Average freight per item: R$19.99.
- Median freight per item: R$16.26.
- Average freight per kilometre: R$0.1615.
- Median freight per kilometre: R$0.0410.
- Pearson correlation: 0.3898.
- Spearman correlation: 0.6320.

Zero-distance records were excluded from freight-per-kilometre calculations.

### Q102 - Freight and Product Characteristics

| Characteristic | Pearson with Freight | Spearman with Freight |
|---|---:|---:|
| Product weight | 0.610 | 0.447 |
| Product volume | 0.587 | 0.369 |
| Shipping distance | 0.390 | 0.632 |
| Product price | 0.414 | 0.434 |

Product weight has the strongest linear association with freight. Estimated shipping distance has the strongest monotonic association.

Products weighing above 20 kg have average freight charges of R$89.12, compared with R$15.23 for products weighing 500 grams or less.

### Q103 - High-Cost Shipping

| Metric | High-Freight Items | Normal-Freight Items |
|---|---:|---:|
| Items | 4,124 | 108,526 |
| Average distance | 940.24 km | 583.62 km |
| Average product weight | 0.81 kg | 2.14 kg |
| Average product volume | 8,241.98 cm3 | 15,509.82 cm3 |
| Average product price | R$17.62 | R$124.57 |
| Average freight | R$24.33 | R$19.83 |

Disproportionate freight charges affect 3.66 percent of items.

They are associated with lower merchandise prices and longer shipping distances rather than heavier products.

### Q104 - Anomalies and Reconciliation

| Anomaly | Count |
|---|---:|
| Missing item distances | 555 |
| Zero-distance items | 26 |
| Extreme estimated distances | 8,610 |
| Orders with negative operational durations | 1,382 |
| Extreme delivery durations | 4,896 |
| High freight charges | 11,613 |
| High freight-per-kilometre ratios | 16,320 |

Statistical anomalies were flagged without automatically deleting the original records.

#### Final Financial Reconciliation

| Metric | Before Integration | After Integration |
|---|---:|---:|
| Order-item records | 112,650 | 112,650 |
| Unique order-item keys | 112,650 | 112,650 |
| Unique orders | 98,666 | 98,666 |
| Merchandise value | R$13,591,643.70 | R$13,591,643.70 |
| Freight value | R$2,251,909.54 | R$2,251,909.54 |

All five reconciliation checks passed.

## 5. Q105 - Business Recommendations

1. Optimize transportation efficiency and evaluate carrier performance.
2. Prioritize problematic shipping routes using rates and affected order counts.
3. Conduct feasibility studies for regional fulfillment centers.
4. Reduce disproportionate freight through bundling and shipment consolidation.
5. Improve geographical and operational data quality.

## 6. Limitations

Haversine distance estimates geographical distance rather than actual transportation routes.

Postal prefix coordinates are approximate. Zero estimated distance does not establish zero actual travel distance.

Delivery timestamps belong to orders rather than individual seller shipments.

Recorded freight charges do not establish actual transportation costs.

Historical correlations do not establish causal relationships or guarantee future savings.

## 7. Conclusion

The marketplace demonstrates substantial interstate shipping activity, regional delivery differences and disproportionate freight charges for some inexpensive products.

Transportation optimization, regional diversification and improved carrier management should receive operational attention.

## 8. Phase Status

- Questions completed: 15 of 15.
- Question range: Q91-Q105.
- Status: Completed.
