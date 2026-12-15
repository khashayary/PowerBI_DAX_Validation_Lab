# Beyond SUM: Five Common DAX Mistakes That Lead to Wrong Business Decisions in Power BI

Assoc. Prof. Dr. Khashayar Yazdani | KayPowerHub

A polished dashboard is not evidence that its calculations are correct. In this fictional retail case, the same 5,000 transactions and star schema produce radically different executive conclusions when the DAX logic changes.

## 1. Revenue: aggregate the expression, not its inputs

`SUM(Quantity) * SUM(UnitPrice)` creates cross terms between unrelated rows and ignores discounts. `SUMX(FactSales, FactSales[Quantity] * FactSales[UnitPrice] * (1 - FactSales[DiscountPct]))` calculates net revenue at transaction grain. Expected results: MYR 30.84 billion versus MYR 5.68 million. Use Revenue Gross as a control to separate the missing discount effect from the aggregation error.

## 2. Profit margin: use the ratio of totals

AVERAGEX over transaction margins weights each transaction equally, whereas overall margin is total profit divided by total net revenue. The benchmark changes from 37.02% to 37.83%. An arithmetic average can still be valid when the intended metric is average transaction margin.

## 3. Customers: count entities rather than rows

COUNTA counts nonblank customer occurrences. DISTINCTCOUNT counts unique customer IDs in the current fact context. The expected count changes from 5,000 to 500. Regional distinct counts cannot generally be added because customers may purchase in multiple regions. The overlap measure counts excess regional memberships, not distinct overlapping people.

## 4. Contribution: define the denominator

Dividing revenue by itself returns 100% for nonzero regions. CALCULATE with REMOVEFILTERS(DimRegion) removes region filters while preserving other filters. Central contributes 43.33% of the full regional denominator. ALLSELECTED offers a different, selection-relative denominator. The sum of the five incorrect shares is 500%, but the incorrect measure evaluated at the grand total is 100%.

## 5. Matrix totals: count qualifying regions

A matrix grand total evaluates a measure in total filter context rather than automatically adding visible cells. The incorrect IF compares aggregate revenue against one regional target. SUMX over VALUES(DimRegion[RegionName]) evaluates the target for each region; ISINSCOPE distinguishes region rows from totals. Three regions meet the MYR 1.16 million annual target, not one. The target count intentionally uses correct revenue in both versions to isolate the total-context error.

## Conclusion

Validate measures against independent benchmarks, test filters, check totals and document business definitions. The same visual design can conceal different business logic. The companion dataset and scripts allow readers to reproduce the experiments.

## Microsoft Learn references

* [SUMX](https://learn.microsoft.com/en-us/dax/sumx-function-dax)
* [AVERAGEX](https://learn.microsoft.com/en-us/dax/averagex-function-dax)
* [DISTINCTCOUNT](https://learn.microsoft.com/en-us/dax/distinctcount-function-dax)
* [REMOVEFILTERS](https://learn.microsoft.com/en-us/dax/removefilters-function-dax)
* [ISINSCOPE](https://learn.microsoft.com/en-us/dax/isinscope-function-dax)
* [VALUES](https://learn.microsoft.com/en-us/dax/values-function-dax)
* [DIVIDE](https://learn.microsoft.com/en-us/dax/divide-function-dax)
