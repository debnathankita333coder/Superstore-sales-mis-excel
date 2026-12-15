# Superstore-sales-mis-excel
End-to-end MIS reporting and order fulfillment SLA audit built in Excel 365 (Web) using Superstore sales data.

## Project Overview
An operational MIS reporting workbook built in *Microsoft Excel for the Web* using the Kaggle Superstore Sales dataset (~9,800 order lines) to support Junior MIS Executive reporting on sales performance, shipping turnaround time, and SLA compliance.

## Workbook Structure
- *Raw_Data:* Unmodified source dataset preserved as a reference baseline.
- *Cleaned_MIS_Data:* Structured as an Excel Table with data cleaning, date/number formatting, and added MIS columns (Order_Month, Dispatch_Days, SLA_Status, Sales_Tier).
- *Data_Audit:* Quality and exception audit using COUNTA, COUNTBLANK, COUNTIF, and IF checks to verify record counts, missing entries, date logic, and 4-day SLA compliance.
- *MIS_Dashboard:* Summary reporting view featuring KPI metrics, PivotTables, charts, and interactive slicers.

## Visuals Included
- *Data Quality & SLA Audit:* data_audit.ss.png
- *Dashboard & Summaries:* MIS-Dashboard.ss.png

## Key Highlights
- Audited *9,800* line-item records and caught missing fields (Ship Date and Customer ID on row 4) prior to reporting.
- Evaluated fulfillment speed against a *4-day shipping SLA* (On-Time vs. Delayed) and segmented orders by revenue tier (Sales_Tier).
- Built monthly (YYYY-MM), regional, shipping-mode, and order-value views for structured management review.
