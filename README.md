# 📊 Adventure Works Sales & Profitability Analysis

End-to-end sales, cost, and profitability analysis on the **Adventure Works** dataset using **MySQL, Excel, Power BI, and Tableau**.

## 🎯 Business question
How are revenue, production costs (COGS), and profit margins performing across product categories, customer segments, sales territories, and time periods?

## 🗂️ Data & Architecture
Star-schema dimensional model built by consolidating multi-period sales records (`FactInternetSales` & `Fact_Internet_Sales_New`) into a unified fact table connected to 5 core dimensions:
- **Fact Table:** `Fact_Sales_Combined` / `Fact Sales Appended`
- **Dimension Tables:** `DimDate`, `DimProduct`, `DimProdCategory`, `DimCustomer`, `DimSalesTerritory`

## 📊 KPIs
Total Net Sales · Total Production Cost (COGS) · Total Profit · Year-over-Year & Quarter-over-Quarter Growth · Monthly Seasonality · Top 5 Products by Revenue · Geographic Revenue Split

## 📸 Dashboard Preview
![Power BI Executive Dashboard](Executive%20dashboard.png)

## 🔧 Technical Workflow Across Tools
- **MySQL (`SQL_Project_Work_Adventure_works.sql`):** Merged historical and new sales tables using `UNION ALL` into `Fact_Sales_Combined`. Engineered financial calendar columns (`ALTER TABLE`, `UPDATE`), standardized null values (`COALESCE`, `IFNULL`, `CASE WHEN`), and joined `DimProduct` and `DimCustomer` (`LEFT JOIN`) to validate revenue, COGS, and profitability.
- **Power BI (`POWER BI PROJECT_ADVENTURE WORKS.pbix`):** Appended multi-year sales tables in Power Query, modeled a 6-table Star Schema, and built custom DAX measures powering an interactive executive dashboard with Year and Quarter slicers.
- **Microsoft Excel (`ADVENTURE WORK PROJECT.xlsb`):** Built a star-schema workbook using Power Query ETL, Pivot Tables, Pivot Charts, KPI cards, and interactive slicers for self-service sales and customer analysis.
- **Tableau (`Tableau Project new.twbx`):** Created interactive visual views and filters tracking regional revenue distribution and sales trends.

## 🔍 Key Analytical Views
- 📈 **Sales vs. Production Cost:** Side-by-side comparison of Net Sales and COGS across calendar years and quarters to track margin stability.
- 📅 **Seasonality & Time-Series Trends:** Year-wise, quarter-wise, and month-wise sales progression to spot seasonal revenue peaks.
- 🏆 **Product & Category Performance:** Ranked Top 5 revenue-generating products alongside category and subcategory breakdowns.
- 🌍 **Customer & Territory Insights:** Customer-level revenue aggregation and geographic sales comparison across territories.

## 📁 Files
- **SQL:** `ADVENTURE WORK PROJECT.sql` (schema consolidation, joins, financial calculations)
- **Power BI:** `ADVENTURE WORK PROJECT.pbix` (Star Schema model, DAX measures, executive dashboard)
- **Tableau:** `ADVENTURE WORK PROJECT.twbx` (packaged interactive Tableau workbook)
- **Excel:** [Download Adventure Works Excel Dashboard (.xlsb)](https://drive.google.com/uc?export=download&id=1VjnYS-MidSmUU2XVp7_2S9esC6n26khn)
- 🔗 **Tableau Public:** https://public.tableau.com/app/profile/mohan.endala/vizzes

## 🧰 Tools
MySQL · Microsoft Excel (Power Query, Pivot Tables) · Power BI (DAX, Star Schema) · Tableau

## 👤 Author & Role
**Endala Mohan** — Collaborated on the end-to-end Adventure Works analytics workflow, contributing to SQL data consolidation and financial queries, Power BI star-schema modeling and DAX measures, Excel Pivot/Power Query reporting, and Tableau visualizations.
