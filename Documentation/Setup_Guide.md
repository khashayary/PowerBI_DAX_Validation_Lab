# Reproduce the lab

1. Install a recent Power BI Desktop version with DAX Query View.
2. Import the five named Excel tables only: FactSales, DimProduct, DimCustomer, DimRegion, DimDate. Do not import ReadMe, Validation or DataDictionary.
3. In Power Query use text for identifiers, Date for dates, whole number for Quantity and UnitPrice, fixed decimal for monetary cost, and decimal number for DiscountPct. Close and Apply.
4. Create active one to many, single direction relationships from DimProduct[ProductID], DimCustomer[CustomerID], DimRegion[RegionID] and DimDate[Date] to the matching fact keys (FactSales[OrderDate] for dates). Mark DimDate as date table and sort Month by MonthNumber.
5. Create the two disconnected calculated tables from DAX/00_Calculated_Tables.dax. Hide Placeholder. Create each measure individually in DAX Measures, in file order 01 through 05. Do not paste an entire measure file into the New Measure formula bar.
6. Format ratios as percentages, monetary measures as MYR and counts as whole numbers. Margin Difference PP is a number in percentage points.
7. Create display folders corresponding to the five measure files. Build the five technical pages, summary, two executive pages and Home navigation.
8. Run individual files in DAX/Queries in DAX Query View. Compare against Validation_Report.md and the workbook Validation sheet.
9. On executive pages synchronize Region, Category and Segment slicers. The annual target KPI and annual regional matrix intentionally ignore Category and Segment via visual interactions; label this scope clearly. Other visuals respond to those slicers. For a fully consistent filtered comparison, use Region only or clear Category and Segment.
10. Save with Home selected. Verify all navigation and reset bookmarks.

## Refresh an existing PBIX

Use Transform data > Data source settings > Change Source to point to the local Dataset workbook. Apply changes and refresh. Do not publish credentials or private source paths unnecessarily.
