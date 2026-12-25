📈 Marketing & Campaign ROI Executive Dashboard (Power BI)


📌 Project Overview

An end-to-end Business Intelligence dashboard built in Microsoft Power BI to evaluate multi-channel D2C marketing performance, customer acquisition efficiency, and full-funnel conversion metrics across 2025–2026.

🎯 Key Business Metrics (DAX Measures)

• Total Ad Spend: Total Spend = SUM(Fact_Marketing[Ad_Spend_INR]) → ₹3.00M
• Total Revenue: Total Revenue = SUM(Fact_Marketing[Revenue_INR]) → ₹56.58M
• Return on Ad Spend (ROAS): ROAS = DIVIDE([Total Revenue], [Total Spend], 0) → 18.87x
• Customer Acquisition Cost (CAC): CAC = DIVIDE([Total Spend], SUM(Fact_Marketing[New_Customers]), 0) → ₹95.13
• Conversion Rate %: Conversion Rate % = DIVIDE(SUM(Fact_Marketing[New_Customers]), SUM(Fact_Marketing[Leads]), 0)

🛠️ Technical Workflow & Data Model

1. Power Query (ETL): Promoted headers (Use First Row as Headers), standardized date data types, and audited column quality across multi-sheet tables.
2. Data Modeling (Snowflake Schema): Connected Dim_Channel → Dim_Campaign → Fact_Marketing alongside a custom CALENDAR Date Table using 1-to-Many relationships.
3. Visual Storytelling: Designed Executive KPI cards, a 4-stage Conversion Funnel (Impressions → Clicks → Leads → New Customers), channel ROAS comparisons, and interactive dropdown slicers.

💡 Key Analytical Insights

• Email & WhatsApp Retargeting achieved the highest return at 76.55x ROAS and lowest CAC (₹24.05), driven by Cart Abandonment Recovery.
• Google Search Ads generated the highest total revenue (₹34.35M) with a 27.41x ROAS.
• Meta Ads (Instagram & Facebook) drove ₹10.52M in revenue at 8.72x ROAS.

📂 Repository Files

• MAFKRTING PBI.pbix — Interactive Power BI Desktop report
• Screenshots covering Overall, Meta Ads, Google Search Ads, YouTube Ads, Retargeting, and Snowflake Schema Model View 
📈 Marketing & Campaign ROI Executive Dashboard (Power BI)


📌 Project Overview

An end-to-end Business Intelligence dashboard built in Microsoft Power BI to evaluate multi-channel D2C marketing performance, customer acquisition efficiency, and full-funnel conversion metrics across 2025–2026.

🖼️ Dashboard Previews & Channel Deep-Dives


1. Overall Marketing Performance (₹56.58M Revenue | 18.87x ROAS)


2. Email & WhatsApp Retargeting (Highest ROAS: 76.55x | Lowest CAC: ₹24.05)


3. Google Search Ads (Highest Revenue Volume: ₹34.35M | 27.41x ROAS)


4. Meta Ads — Instagram & Facebook (₹10.52M Revenue | 8.72x ROAS)


5. YouTube Video Ads (Top-of-Funnel Awareness | ₹768.78K Revenue)


6. Snowflake Schema Data Model (Dim_Channel → Dim_Campaign → Fact_Marketing)


🎯 Key Business Metrics (DAX Measures)

• Total Ad Spend: Total Spend = SUM(Fact_Marketing[Ad_Spend_INR]) → ₹3.00M
• Total Revenue: Total Revenue = SUM(Fact_Marketing[Revenue_INR]) → ₹56.58M
• Return on Ad Spend (ROAS): ROAS = DIVIDE([Total Revenue], [Total Spend], 0) → 18.87x
• Customer Acquisition Cost (CAC): CAC = DIVIDE([Total Spend], SUM(Fact_Marketing[New_Customers]), 0) → ₹95.13
• Conversion Rate %: Conversion Rate % = DIVIDE(SUM(Fact_Marketing[New_Customers]), SUM(Fact_Marketing[Leads]), 0)

🛠️ Technical Workflow

1. Power Query (ETL): Promoted headers (Use First Row as Headers), standardized date data types, and audited column quality across multi-sheet tables.
2. Data Modeling (Snowflake Schema): Connected Dim_Channel → Dim_Campaign → Fact_Marketing alongside a custom CALENDAR Date Table using 1-to-Many relationships.
3. Visual Storytelling: Designed Executive KPI cards, a 4-stage Conversion Funnel (Impressions → Clicks → Leads → New Customers), channel ROAS comparisons, and interactive dropdown slicers.
4. 📈 Marketing & Campaign ROI Executive Dashboard (Power BI)


📌 Project Overview

An end-to-end Business Intelligence dashboard built in Microsoft Power BI to evaluate multi-channel D2C marketing performance, customer acquisition efficiency, and full-funnel conversion metrics across 2025–2026.

🖼️ Dashboard Previews & Channel Deep-Dives


1. Overall Marketing Performance (₹56.58M Revenue | 18.87x ROAS)


2. Email & WhatsApp Retargeting (Highest ROAS: 76.55x | Lowest CAC: ₹24.05)


3. Google Search Ads (Highest Revenue Volume: ₹34.35M | 27.41x ROAS)


4. Meta Ads — Instagram & Facebook (₹10.52M Revenue | 8.72x ROAS)


5. YouTube Video Ads (Top-of-Funnel Awareness | ₹768.78K Revenue)


6. Snowflake Schema Data Model (Dim_Channel → Dim_Campaign → Fact_Marketing)


🎯 Key Business Metrics (DAX Measures)

• Total Ad Spend: Total Spend = SUM(Fact_Marketing[Ad_Spend_INR]) → ₹3.00M
• Total Revenue: Total Revenue = SUM(Fact_Marketing[Revenue_INR]) → ₹56.58M
• Return on Ad Spend (ROAS): ROAS = DIVIDE([Total Revenue], [Total Spend], 0) → 18.87x
• Customer Acquisition Cost (CAC): CAC = DIVIDE([Total Spend], SUM(Fact_Marketing[New_Customers]), 0) → ₹95.13
• Conversion Rate %: Conversion Rate % = DIVIDE(SUM(Fact_Marketing[New_Customers]), SUM(Fact_Marketing[Leads]), 0)

🛠️ Technical Workflow

1. Power Query (ETL): Promoted headers (Use First Row as Headers), standardized date data types, and audited column quality across multi-sheet tables.
2. Data Modeling (Snowflake Schema): Connected Dim_Channel → Dim_Campaign → Fact_Marketing alongside a custom CALENDAR Date Table using 1-to-Many relationships.
3. Visual Storytelling: Designed Executive KPI cards, a 4-stage Conversion Funnel (Impressions → Clicks → Leads → New Customers), channel ROAS comparisons, and interactive dropdown slicers.
