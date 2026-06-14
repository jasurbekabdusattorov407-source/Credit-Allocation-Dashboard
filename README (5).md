Credit Allocation by Client Type Dashboard

I built this dashboard to track credit distribution across business segments and regions in Uzbekistan - how much is allocated, how well targets are met, and how daily volumes shift across Urta Biznes, Kichik Biznes, and program-based lending.

Tool: Power BI


How I built it

Data model follows a star schema - one fact table (kredit ajratish) connected to multiple dimension tables including Dim_Branch, Dim_ClientType, Dim_Segment, Dim_Currency, Dim_Date, and Dim_Product. All relationships are managed through Power BI model view.

I used Power Query Editor to clean and transform the raw data before loading it into the model. This included handling data types, removing unnecessary columns, and shaping the tables to work properly with DAX measures.

All metrics on the dashboard are built with DAX. This includes calculated measures for execution rates, daily change, interest rate breakdowns by currency, and color-coded conditional formatting logic using IF statements that return hex color codes dynamically.

The dashboard is fully interactive. Clicking any row in the regional table or any segment in the donut charts instantly updates all the KPI cards at the top. Slicers for Region Name and Client Type also filter everything across the page at once.


What's inside

Main dashboard covers total credit allocation of 1.94T UZS across all regions. Data is broken down by business segment, client type, and program type. Regions are filterable and the table shows execution rates with color-coded performance indicators.

Key metrics

Total Credit Allocated: 1.94T
Average Interest Rate: 18.33%
Urta Biznes (Mid Business): 597.37bn
Kichik Biznes (Small Business): 259.36bn
Dasturlar Doirasida (Program-based): 1316.16bn

Interest Rate Breakdown by Currency

UZS: 22.38%
USD: 11.08%
EUR: 11.01%

UZS loans carry significantly higher rates. Clients borrowing in foreign currency get lower rates.

Execution Rate by Segment

Urta Biznes execution: 13.59% of plan (4.40T target)
Kichik Biznes execution: 32.02% of plan (810.05bn target)
Dasturlar Doirasida execution: 67.00% of plan (1.96T target)

Program-based lending is closest to target. Mid and small business segments are underperforming significantly against their plans.

Regional Performance (top performers)

Surxondaryo: 100.00% Urta, 97.37% Kichik
Namanagan: 19.27% Urta, 100.00% Kichik
Jizzax: 46.00% Urta, 100.00% Kichik
Toshkent: 43.46% Urta, 90.23% Kichik

Some regions hit 100% on one segment while underperforming heavily on another. No single region is strong across all three segments.

Client Type Breakdown

Yuridik shaxs (Legal entities): 1.24T (63.97%)
Jismoniy shaxs (Individuals): 0.7T (36.03%)

Legal entities dominate the portfolio. Individual clients are a smaller but still significant portion.

Segment Distribution

Dasturlar Doirasida: 1.32T (83.54%)
Kichik Biznes: 0.26T (16.46%)

Program-based lending makes up the vast majority of the portfolio by volume.

Color coding in the table

Green: execution above 70%
Yellow: execution between 40% and 70%
Red: execution below 40%

This makes it easy to spot which regions are struggling and which are on track at a glance.

Quick takeaways

- Total plan is not being met: overall execution is well below 100% across segments
- Dasturlar Doirasida is the strongest segment at 67% execution
- Urta Biznes is the weakest at only 13.59% of plan
- Legal entities make up nearly 64% of all credit volume
- Regional performance is uneven - some regions excel in one segment and fail in another

What I learned

The gap between plan and actual is much larger than expected for Urta and Kichik Biznes. These segments need more attention and possibly revised targets or stronger outreach.

Program-based lending is clearly the most reliable channel right now at 67% execution. It should be studied to understand what makes it work better than the other two segments.

Interest rate differences across currencies are significant - a 10+ percentage point gap between UZS and foreign currency loans. This likely influences which clients choose which products.

Connect with me

LinkedIn: https://www.linkedin.com/in/jasurbek-abdusattorov-46a39439b
GitHub: https://github.com/jasurbekabdusattorov407-source
