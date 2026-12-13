# Phase 5 - Payment Analysis

## 1. Objective

Analyze customer payment behavior, payment methods, installment preferences, transaction values and financial anomalies.

## 2. Dataset Overview

- Dataset: olist_order_payments_dataset.csv
- Notebook: ../notebooks/05_payment_analysis.ipynb
- Records: 103,886
- Columns: 5
- Unique orders: 99,440
- Payment methods: 5
- Missing values: 0
- Duplicate records: 0
- Duplicate composite keys: 0

## 3. Methodology

- Dataset inspection and validation.
- Descriptive statistical analysis.
- Payment value segmentation using pandas cut.
- Payment method aggregation.
- Installment distribution analysis.
- Pearson and Spearman correlation analysis.
- Order-level payment aggregation.
- IQR-based anomaly detection.
- Financial reconciliation.

## 4. Business Questions and Results

### Q61 - Dataset Inspection

The dataset contains 103,886 payment records associated with 99,440 unique orders.

No missing values, duplicate records or duplicate composite keys were detected.

Nine zero-value payments, two zero-installment records and three undefined payment methods require investigation.

### Q62-Q64 - Payment Value Analysis

| Metric | Result |
|---|---:|
| Total recorded payments | R$16,008,872.12 |
| Average payment | R$154.10 |
| Median payment | R$100.00 |
| Maximum payment | R$13,664.08 |
| Standard deviation | R$217.49 |
| First quartile | R$56.79 |
| Third quartile | R$171.84 |
| Skewness | 9.25 |
| High-value outliers | 7,981 |

Payment values are strongly right-skewed.

Approximately 86.92 percent of payment records have a value of R$250 or less.

High-value statistical outliers represent 7.68 percent of records but contribute approximately 34.06 percent of recorded payment value.

### Q65-Q67 - Payment Methods

| Method | Records | Total Value | Value Share |
|---|---:|---:|---:|
| Credit card | 76,795 | R$12,542,084.19 | 78.34 percent |
| Boleto | 19,784 | R$2,869,361.27 | 17.92 percent |
| Voucher | 5,775 | R$379,436.87 | 2.37 percent |
| Debit card | 1,529 | R$217,989.79 | 1.36 percent |
| Undefined | 3 | R$0.00 | 0 percent |

Credit cards dominate payment activity. Credit cards and boleto together account for approximately 96.26 percent of recorded payment value.

### Q68-Q70 - Installment Analysis

- Average installments: 2.85.
- Median installments: 1.
- Maximum installments: 24.
- Multiple-installment records: 51,338.
- Overall multiple-installment usage: 49.42 percent.
- Credit card multiple-installment usage: 66.85 percent.

| Correlation | All Eligible Payments | Credit Cards |
|---|---:|---:|
| Pearson | 0.331 | 0.376 |
| Spearman | 0.411 | 0.478 |

Higher payment values are positively associated with higher installment counts. This relationship does not establish causation.

### Q71-Q73 - Order-Level Payment Analysis

- Unique orders: 99,440.
- Average recorded payment per order: R$160.99.
- Median recorded payment per order: R$105.29.
- Orders with multiple payment records: 2,961.
- Orders with multiple payment methods: 2,246.
- Maximum payment records per order: 29.
- Maximum payment methods per order: 2.

Order-level aggregation prevents orders with multiple payment records from being incorrectly counted as separate orders.

### Q74 - Payment Anomalies

| Anomaly | Count |
|---|---:|
| Zero-value payments | 9 |
| Negative payments | 0 |
| Zero installments | 2 |
| Undefined payment methods | 3 |
| High payment values | 7,981 |
| High installment counts | 6,313 |
| Multiple payment records per order | 2,961 |

Statistical outliers should be investigated rather than automatically removed.

## 5. Q75 - Business Recommendations

1. Prioritize credit card processing reliability.
2. Maintain alternative payment methods to reduce concentration risk.
3. Evaluate installment incentives through controlled experiments.
4. Investigate undefined methods and zero-installment records.
5. Preserve legitimate high-value transactions.
6. Collect payment processing fees and financing cost information.
7. Integrate payment information with other marketplace datasets.

## 6. Financial Reconciliation

- Total recorded payment value: Passed.
- Payment record count: Passed.
- Unique order count: Passed.

All three verification checks passed after order-level aggregation.

## 7. Limitations

Recorded payment values do not represent net profit. Processing fees, financing expenses, refunds, chargebacks and operating costs are unavailable.

Correlation does not establish the causal effect of installment availability on spending.

## 8. Conclusion

Credit cards dominate marketplace payment activity. Installment usage and payment concentration present important operational opportunities and risks.

## 9. Phase Status

- Questions completed: 15 of 15.
- Question range: Q61-Q75.
- Status: Completed.
