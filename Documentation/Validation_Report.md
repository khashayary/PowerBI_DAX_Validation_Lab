# Validation report

Expected values originate from the supplied synthetic workbook. Actual Power BI query outputs and screenshots must be checked by the publisher; this package does not contain executed Power BI results.

| Metric | Expected |
|---|---:|
| Transactions | 5,000 |
| Incorrect revenue | 30,840,263,975.00 |
| Net revenue | 5,682,640.50 |
| Cost | 3,532,706.16 |
| Profit | 2,149,934.34 |
| Average transaction margin | 37.02% |
| Overall margin | 37.83% |
| Unique customers | 500 |
| Regions achieved | 3 |
| Company target | 5,800,000.00 |
| Target variance | -117,359.50 |

| Region | Net revenue (MYR) | Share | Achieved |
|---|---:|---:|---:|
| Central | 2,462,017.75 | 43.33% | 1 |
| Northern | 1,388,203.00 | 24.43% | 1 |
| Southern | 1,162,962.25 | 20.47% | 1 |
| East Coast | 458,277.25 | 8.06% | 0 |
| East Malaysia | 211,180.25 | 3.72% | 0 |

Rounded shares may not sum to exactly 100%. Compare unrounded ratios using a tolerance, and currency to the nearest cent. Monthly revenue sum should equal annual revenue. With Central and Northern selected, the correct target count is two. With East Coast and East Malaysia selected, it is zero. The fixed annual target is not prorated for product or segment filters.

See Expected_Results.csv for the original workbook benchmark rows. Workbook aliases Total Revenue, Unique Customers and Regional Contribution correspond to Revenue Correct, Customers Correct and Contribution Correct. Record actual values in the workbook or retain query screenshots. Do not mark tests passed without checking.
