# -Financial-Sales-Dashboard-📊 Financial & Sales Executive Dashboard (Power BI)


📌 Project Overview

An interactive Financial & Sales Executive Dashboard built in Microsoft Power BI to track global revenue, profitability, segment performance, and year-over-year (YoY) business growth.

🎯 Key Business Metrics (DAX Measures)

• Total Sales: SUM(financials[Sales]) → $118.73M
• Total Profit: SUM(financials[Profit]) → $16.89M
• Overall Profit Margin %: DIVIDE([Total Profit], [Total Sales], 0) → 14.23%
• Segment Contribution (CALCULATE & ALL): Government segment drives $52.50M in sales (44.22% of total revenue) with a 21.69% profit margin.
• Time Intelligence (SAMEPERIODLASTYEAR): Built PY Sales and YoY Growth % using a dedicated CALENDARAUTO() Date Table.

🛠️ Technical Workflow

1. Power Query (ETL): Audited data types, checked column quality, removed duplicate tables, and created custom Profit Margin % columns.
2. Data Modeling (Star Schema): Established a 1-to-Many relationship between Date Table[Date] and financials[Date].
3. Executive Storytelling: Designed KPI cards, dynamic Segment dropdown slicers, country-wise revenue charts, and monthly profit trends.

📂 Repository Contents

• Financial_Executive_Dashboard.pbix — Interactive Power BI Desktop report
• screenshots/ — Segment-wise dashboard views and Star Schema Model View