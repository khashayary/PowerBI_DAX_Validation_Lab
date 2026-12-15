# Beyond SUM | Power BI DAX Validation Lab

**Five Common DAX Mistakes That Lead to Wrong Business Decisions in Power BI**

By Assoc. Prof. Dr. Khashayar Yazdani | KayPowerHub

A reproducible educational case study using fictional Nexora Retail Malaysia sales data for 2025. Two executive dashboards use the same semantic model but different calculation logic. Five technical pages explain the errors and a consolidated page compares the results.

## Expected results

| Case | Incorrect | Correct |
|---|---:|---:|
| Revenue (MYR) | 30,840,263,975.00 | 5,682,640.50 |
| Profit margin | 37.02% | 37.83% |
| Purchasing customers | 5,000 | 500 |
| Central revenue contribution | 100% | 43.33% |
| Regions achieving target | 1 | 3 |

These are dataset benchmarks, not claims about a real company. The incorrect revenue expression also omits discounts; the gross revenue measure isolates that confounder.

## Explore

* [Dataset](Dataset/Nexora_Retail_DAX_Lab.xlsx)
* [Power BI report folder](PowerBI/)
* [DAX measure definitions and queries](DAX/)
* [Setup guide](Documentation/Setup_Guide.md)
* [Technical article](Documentation/Technical_Article.md)
* [Validation report](Documentation/Validation_Report.md)
* [Data dictionary](Documentation/Data_Dictionary.csv)
* [Screenshots](Screenshots/)

## Quick start

Download the repository, open the PBIX in a recent Power BI Desktop version, and update the workbook source path if necessary. Alternatively rebuild from the five named Excel tables and the DAX definitions. See the setup guide for relationships and measure creation order.

## Learning outcomes

Understand row context, filter context, weighted ratios, distinct counts, denominator scope and nonadditive matrix totals. Compare the executive pages under identical filters. The annual regional target is MYR 1,160,000 per region.

## Author

[GitHub](https://github.com/khashayary) | [YouTube](https://www.youtube.com/@KAYPOWERHUB) | [Fabric Community](https://community.fabric.microsoft.com/users/khashayar/615021)

## License

See LICENSE. Branding is excluded from the proposed MIT license. This project is independent educational material and is not an official Microsoft product.
