Airline On-Time Performance Analysis 

📌 Project Overview

This project analyzes U.S. airline on-time performance using flight data adapted from the U.S. Department of Transportation – Bureau of Transportation Statistics. The purpose was to provide actionable insights for improving airline operations, customer satisfaction, and profitability.

The analysis was performed using AWS Athena, S3, and Glue Crawlers to handle large datasets efficiently, with SQL queries forming the foundation of the insights. Results were summarized in a business-style report with visualizations and recommendations.

🔎 Key Business Questions

The analysis answered five critical questions:

Which airlines have the most flights by year?

When is the best time to fly to minimize delays? (time of day, day of week, time of year)

Do older planes suffer more delays?

How does flight volume between locations change over time?

What percentage of flights are delayed by weather per airport?

📈 Insights & Findings
Airlines with the Most Flights

American Airlines and Delta Air Lines lead in flight volumes across 2023–2024.

Delta, United, and Southwest showed slight declines, while JetBlue remained stable
.

Best Times to Fly

Time of Day: Early morning (5–7 AM) flights had the fewest delays; delays peaked between 3–9 PM.

Day of Week: Tuesdays had the lowest delays; Mondays and weekends had the highest.

Time of Year: November–December had fewer delays, while July saw the most disruptions
.

Older Planes and Delays

Analysis of tail numbers showed newer aircraft (2024) sometimes had the highest delay percentages, while older planes (2001) often performed better.

Insight: Operational efficiency, not age, is the key factor in delay performance
.

Flight Volumes Over Time

Major hubs (Atlanta, Dallas/Fort Worth, Denver) dominate volumes but show slight declines.

Smaller airports like Gustavus, AK, saw modest growth
.

Weather Delays

Highest delay airports: Elko, NV & Bemidji, MN (>40% weather delays).

Lowest delay airports: Long Beach, CA & Los Angeles, CA (minimal delays).

Northern airports are more prone to weather-related disruptions
.

💡 Recommendations

Optimize Scheduling: Prioritize early morning, midweek, and low-delay months.

Improve New Aircraft Operations: Address inefficiencies in maintenance and deployment of newer planes.

Mitigate Weather Challenges: Strengthen contingency plans at northern airports with severe weather patterns.

Leverage Low-Delay Aircraft: Adopt best practices from well-performing planes.

Dynamic Capacity Management: Align resources with demand trends across regions
.

🗂️ Deliverables

Assignment_A1_Report.pdf – Full business report with executive summary, charts, and recommendations.

A1_SQL_Code.txt – SQL queries executed in AWS Athena.

README.md – This project overview file.

🚀 Key Takeaways

Airline on-time performance is driven more by operational practices than aircraft age.

Scheduling, weather resilience, and demand alignment are the most impactful levers for improving efficiency.

Insights enable airlines to achieve higher customer satisfaction, cost efficiency, and competitive positioning in the travel market
