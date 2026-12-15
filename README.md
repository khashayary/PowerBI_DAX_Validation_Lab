
<p align="center">
  <img src="KayPowerHub_Logo.png" width="100">
  <img src="Branding/Nexora_Logo.png" width="180">
</p>

# Beyond SUM | Power BI DAX Validation Lab

### Five Common DAX Mistakes That Lead to Wrong Business Decisions in Power BI

**Developed by Assoc. Prof. Dr. Khashayar Yazdani | KayPowerHub**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-142B49?style=for-the-badge)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)

## Project Overview

A visually impressive dashboard does not necessarily
represent accurate business intelligence.

Beyond SUM is a reproducible educational Power BI
project demonstrating how incorrect DAX calculations
can significantly influence business decisions.

Using a fictional Malaysian retail company, Nexora
Retail Malaysia, this project compares incorrect and
correct DAX calculations using the same dataset,
semantic model and dashboard design.

![Project Home Page](Screenshots/01_Home_Page.png)

## Project at a Glance

| Component | Details |
|---|---|
| Sales Transactions | 5,000 |
| Customers | 500 |
| Products | 40 |
| Regions | 5 |
| Reporting Period | 2025 |
| Technical DAX Cases | 5 |
| Executive Dashboards | 2 |

## Executive Dashboard Comparison

### Misleading Intelligence

The following dashboard intentionally uses incorrect
DAX expressions to demonstrate misleading business
results.

![Misleading Dashboard](Screenshots/10_Misleading_Executive_Dashboard.png)

### Corrected Intelligence

The same dashboard, using validated DAX logic.

![Corrected Dashboard](Screenshots/11_Corrected_Executive_Dashboard.png)

## Consolidated Technical Results

| Technical Case | Incorrect | Correct |
|---|---:|---:|
| Revenue | RM 30.84B | RM 5.68M |
| Profit Margin | 37.02% | 37.83% |
| Unique Customers | 5,000 | 500 |
| Central Revenue Contribution | 100% | 43.33% |
| Regions Achieving Target | 1 | 3 |

![Validation Summary](Screenshots/08_DAX_Validation_Summary.png)

## Five DAX Technical Cases

### Case 01: Revenue Aggregation

Understand the difference between column aggregation
and transaction level calculations using SUM and SUMX.

The incorrect expression also omits discounts.
The gross revenue measure helps isolate this issue.

![Revenue Validation](Screenshots/03_Revenue_Validation.png)

### Case 02: Profit Margin

Understand why averaging individual transaction
margins differs from calculating the overall
revenue weighted profit margin.

![Profit Margin](Screenshots/04_Profit_Margin_Validation.png)

### Case 03: Unique Customer Count

Explore the difference between counting transaction
records and identifying unique purchasing customers.

![Customer Count](Screenshots/05_Customer_Count_Validation.png)

### Case 04: Regional Revenue Contribution

Understand filter context, denominator scope and
the role of CALCULATE and REMOVEFILTERS.

![Regional Contribution](Screenshots/06_Regional_Contribution_Validation.png)

### Case 05: Matrix Grand Totals

Explore nonadditive calculations, evaluation context,
ISINSCOPE, VALUES and SUMX.

The annual revenue target is RM 1,160,000 per region.

![Matrix Totals](Screenshots/07_Matrix_Total_Validation.png)

## Semantic Model

The project follows a star schema architecture
consisting of one sales fact table and four
dimension tables.

![Semantic Model](Screenshots/02_Semantic_Model.png)

## DAX Query Validation

DAX Query View provides a direct method of evaluating
measures independently of report visuals.

![DAX Query Validation](Screenshots/09_DAX_Query_Validation.png)

## Professional Measure Organization

Measures are organized into logical display folders
to improve readability and maintainability.

![Measure Organization](Screenshots/12_DAX_Measure_Organization.png)

## Repository Structure

| Folder | Description |
|---|---|
| [Dataset](Dataset/) | Synthetic retail dataset |
| [PowerBI](PowerBI/) | Complete Power BI report |
| [DAX](DAX/) | DAX expressions and validation queries |
| [Documentation](Documentation/) | Technical documentation |
| [Screenshots](Screenshots/) | Report and validation screenshots |
| [Branding](Branding/) | Project branding and theme |

## Download and Getting Started

1. Download or clone this repository.
2. Open the PBIX file using a recent version of
   Power BI Desktop.
3. Update the Excel data source path if required.
4. Open the Home page.
5. Explore the five technical validation cases.
6. Compare the two executive dashboards.
7. Execute the DAX validation queries.

## Technical Documentation

* [Dataset](Dataset/Nexora_Retail_DAX_Lab.xlsx)
* [Setup Guide](Documentation/Setup_Guide.md)
* [Technical Article](Documentation/Technical_Article.md)
* [Validation Report](Documentation/Validation_Report.md)
* [Data Dictionary](Documentation/Data_Dictionary.csv)
* [Expected Results](Documentation/Expected_Results.csv)
* [DAX Scripts](DAX/)

## Learning Outcomes

* Understand row context and filter context.
* Apply appropriate DAX iterator functions.
* Calculate accurate weighted ratios.
* Distinguish record counts from unique entity counts.
* Control filter context in percentage calculations.
* Understand nonadditive matrix grand totals.
* Validate DAX measures using reproducible queries.
* Develop reliable business intelligence solutions.

## Official Microsoft References

* [SUM](https://learn.microsoft.com/en-us/dax/sum-function-dax)
* [SUMX](https://learn.microsoft.com/en-us/dax/sumx-function-dax)
* [AVERAGEX](https://learn.microsoft.com/en-us/dax/averagex-function-dax)
* [CALCULATE](https://learn.microsoft.com/en-us/dax/calculate-function-dax)
* [DISTINCTCOUNT](https://learn.microsoft.com/en-us/dax/distinctcount-function-dax)
* [REMOVEFILTERS](https://learn.microsoft.com/en-us/dax/removefilters-function-dax)
* [ISINSCOPE](https://learn.microsoft.com/en-us/dax/isinscope-function-dax)
* [VALUES](https://learn.microsoft.com/en-us/dax/values-function-dax)

## Author

**Assoc. Prof. Dr. Khashayar Yazdani**

Microsoft Certified Trainer  
Microsoft Certified Power BI Data Analyst Associate  
Founder of KayPowerHub

* [LinkedIn](https://www.linkedin.com/in/khashayary/)
* [GitHub](https://github.com/khashayary)
* [YouTube](https://www.youtube.com/@KAYPOWERHUB)
* [Microsoft Fabric Community](https://community.fabric.microsoft.com/users/khashayar/615021)

## Community Contributions

Feedback, technical discussions, alternative DAX
solutions and suggestions for improvement are welcome.

Please use GitHub Issues to share your observations
or propose additional DAX validation scenarios.

## License and Disclaimer

See [LICENSE](LICENSE) and
[License Scope](Documentation/License_Scope.md).

Branding assets are excluded from the software license.

Nexora Retail Malaysia is a fictional company.
All data is synthetic and intended for educational
purposes.

The incorrect calculations are intentional examples
and should not be used in production reporting.

This is an independent educational project and is
not an official Microsoft product.

---

**Same Data. Same Model. Different DAX Logic.
Different Business Decisions.**

Copyright 2026 Khashayar Yazdani | KayPowerHub
