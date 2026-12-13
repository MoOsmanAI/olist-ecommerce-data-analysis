# Phase 6 - Seller Performance Analysis

## 1. Objective

Evaluate seller distribution, commercial performance, product specialization, geographical concentration and freight efficiency.

## 2. Datasets

- Primary dataset: olist_sellers_dataset.csv
- Secondary dataset: olist_order_items_dataset.csv
- Notebook: ../notebooks/06_seller_analysis.ipynb
- Total sellers: 3,095
- Seller dataset columns: 4
- Order-item records: 112,650

## 3. Methodology

- Dataset inspection and geographical validation.
- State, city and postal prefix aggregation.
- Geographical concentration analysis.
- Validated many-to-one dataset merging.
- Seller-level commercial aggregation.
- Seller activity segmentation.
- Product specialization analysis.
- Regional productivity indices.
- Pearson and Spearman correlation analysis.
- IQR-based outlier detection.

## 4. Business Questions and Results

### Q76 - Dataset Inspection

- Unique sellers: 3,095.
- Missing values: 0.
- Duplicate records: 0.
- Duplicate seller IDs: 0.
- Invalid state abbreviations: 0.
- Invalid postal code formats: 0.
- Suspicious city names containing digits: 1.

Postal code prefixes were loaded as strings to preserve leading zeros.

Inconsistent city spellings remain a geographical data quality limitation.

### Q77-Q80 - Geographical Distribution

| Metric | Result |
|---|---:|
| Represented federative units | 23 |
| Distinct recorded city names | 611 |
| State-city combinations | 636 |
| Postal code prefixes | 2,246 |
| State-city combinations with one seller | 369 |
| State-city combinations with fewer than five sellers | 534 |
| Postal prefixes containing one seller | 1,709 |
| Postal prefixes containing multiple sellers | 537 |

#### Leading States by Seller Population

| State | Sellers | Share |
|---|---:|---:|
| SP | 1,849 | 59.74 percent |
| PR | 349 | 11.28 percent |
| MG | 244 | 7.88 percent |
| SC | 190 | 6.14 percent |
| RJ | 171 | 5.53 percent |

#### Geographical Concentration

- Top three states: 78.90 percent of sellers.
- Top five states: 90.57 percent of sellers.
- Top ten states: 98.35 percent of sellers.
- Top ten state-city combinations: 40.52 percent of sellers.
- Top fifty state-city combinations: 62.20 percent of sellers.

The seller population is geographically concentrated in southeastern and southern Brazil.

### Q81 - Dataset Integration

Seller information was merged with order items using seller_id and many-to-one relationship validation.

| Metric | Before Merge | After Merge |
|---|---:|---:|
| Records | 112,650 | 112,650 |
| Unique sellers | 3,095 | 3,095 |
| Unique orders | 98,666 | 98,666 |
| Merchandise value | R$13,591,643.70 | R$13,591,643.70 |
| Freight value | R$2,251,909.54 | R$2,251,909.54 |

All order-item records matched a seller. All sellers had associated order items. No accidental row multiplication occurred.

### Q82-Q83 - Seller Commercial Performance

| Activity Group | Units per Seller | Sellers | Seller Share | Sales Share |
|---|---|---:|---:|---:|
| Very Low | 1-5 | 1,343 | 43.39 percent | 4.73 percent |
| Low | 6-20 | 882 | 28.50 percent | 12.49 percent |
| Moderate | 21-50 | 408 | 13.18 percent | 13.99 percent |
| High | 51-100 | 226 | 7.30 percent | 15.62 percent |
| Very High | 101-500 | 207 | 6.69 percent | 33.26 percent |
| Exceptional | Above 500 | 29 | 0.94 percent | 19.91 percent |

Low and very-low activity sellers represent 71.89 percent of sellers but generate only 17.22 percent of merchandise value.

Seller registration dates and active selling periods should be considered before interpreting low activity as poor performance.

### Q84 - Product Specialization

- Average distinct products sold per seller: 11.13.
- Median distinct products: 4.
- Maximum distinct products: 399.
- Sellers with exactly one distinct product: 746.
- Sellers with fewer than five distinct products: 1,692.
- Sellers with more than 100 distinct products: 46.
- Pearson correlation with merchandise value: 0.654.
- Spearman correlation with merchandise value: 0.786.

Recorded product variety is positively associated with merchandise value. The relationship does not prove that expanding product catalogues causes higher sales.

### Q85-Q87 - Regional Commercial Performance

| State | Merchandise Value |
|---|---:|
| SP | R$8,753,396.21 |
| PR | R$1,261,887.21 |
| MG | R$1,011,564.74 |
| RJ | R$843,984.22 |
| SC | R$632,426.07 |
| RS | R$378,559.54 |
| BA | R$285,561.56 |

Sao Paulo generates approximately 64.40 percent of merchandise value.

#### Regional Productivity

Productivity index is calculated by dividing regional merchandise value share by regional seller population share.

| State | Sellers | Productivity Index |
|---|---:|---:|
| MA | 1 | 8.29 |
| BA | 19 | 3.42 |
| PE | 9 | 2.31 |
| RJ | 171 | 1.12 |
| SP | 1,849 | 1.08 |

Bahia and Pernambuco deserve further investigation. Maranhao has only one seller, making generalization inappropriate.

Ibitinga also demonstrates substantial commercial performance relative to its seller population.

### Q88 - Freight Performance

- Total recorded freight: R$2,251,909.54.
- Freight-to-merchandise ratio: approximately 16.57 percent.
- Items with freight exceeding price: 4,124.

Regional freight differences require additional information about customer locations, shipping distances, product dimensions and carrier performance.

### Q89 - Correlation and Outlier Analysis

| Relationship | Pearson Correlation |
|---|---:|
| Units and unique orders | 0.99 |
| Units and freight | 0.94 |
| Merchandise value and freight | 0.84 |
| Units and merchandise value | 0.80 |
| Product variety and merchandise value | 0.65 |
| Average item price and merchandise value | 0.10 |

Statistical outliers include 380 sellers by merchandise value, 416 by units and 356 by distinct products.

High-performing sellers should not be removed merely because they are statistical outliers.

## 5. Q90 - Business Recommendations

1. Retain and support high-performing sellers.
2. Diversify geographical concentration without weakening existing markets.
3. Improve low-activity seller performance through training and analytical support.
4. Test product catalogue expansion through controlled experiments.
5. Improve freight efficiency and investigate expensive shipping patterns.

## 6. Limitations

Merchandise values do not establish seller profitability.

Product acquisition costs, commissions, taxes, advertising expenses, inventory costs and actual transportation costs are unavailable.

Recorded city names require standardization. Unique orders may overlap between sellers and geographical groups.

## 7. Conclusion

Seller activity and merchandise value demonstrate significant commercial and geographical concentration.

The marketplace should prioritize seller retention, targeted seller development, regional diversification and further logistics investigation.

## 8. Phase Status

- Questions completed: 15 of 15.
- Question range: Q76-Q90.
- Status: Completed.
