# US Airline Delay Analysis (2019–2023)
 
Exploratory data analysis of US airline arrival delays, done entirely in Microsoft Excel.

 ![Dashboard](dashboard/dashboard.png)
 
## Questions
 
- Which airlines have the highest and lowest delay rates?
- Which months are worst for delays?
- How has the delay rate changed over the years?
- What causes most of the delay time?
 
## Data
 
Monthly totals for each airline at each airport, from January 2019 to August 2023. One row is one airline, at one airport, in one month.
 
| Column | Meaning |
|---|---|
| `year`, `month` | Time period |
| `carrier_name` | Airline |
| `airport`, `airport_name` | Airport code and name |
| `arr_flights` | Arriving flights |
| `arr_del15` | Flights arriving 15 or more minutes late |
| `arr_cancelled` | Cancelled flights |
| `arr_delay` | Total arrival delay time |
| `carrier_delay`, `weather_delay`, `late_aircraft_delay` | Delay time by cause |
 
## Process
 
1. **Preparation:** kept the raw data untouched and worked on a copy, formatted as an Excel table.
2. **Cleaning:** removed 338 rows with missing flight or delay counts, leaving 92,139 rows.
3. **New columns:** `delay_rate`, `cancel_rate`, `other_delay` (delay time not covered by the three listed causes) and `date`.
4. **Analysis:** descriptive statistics, correlation, a histogram, PivotTables and PivotCharts.
5. **Dashboard:** KPI cards, four charts and a year slicer.
 
Overall delay rate is calculated as total delayed flights divided by total arriving flights, not as an average of row percentages.
 
## Key insights
 
- **17.81%** of arriving flights were delayed (about 5.23 million of 29.38 million).
- **JetBlue** had the highest delay rate (26.08%) and **Endeavor Air** the lowest (12.67%).
- **June** was the worst month (22.75%) and **September** the best (13.24%), with a second peak in December (20.51%).
- Comparing January–August, the delay rate fell to 9.50% in 2020, likely due to COVID-19, and reached 22.52% in 2023, above 2019 (19.95%).
- **Late aircraft** (38%) and **carrier issues** (36%) were the largest causes of delay time in January–August across all years.
- Arriving flights correlate strongly with delayed flights (r = 0.91) but not with delay rate (r = 0.006).
 
## Recommendations
 
- **Travellers:** where plans are flexible, September to November has lower delay rates than the summer months and December.
- **Airlines:** review turnaround times and schedule buffers, since late-arriving aircraft are a leading cause of delay time.
 
## Limitations
 
- The data is monthly, so it cannot show delays by route, day or time of day.
- 2023 covers January to August only.
- `other_delay` is a remainder and should not be attributed to a specific cause.
- The analysis shows patterns, not proof of what causes them.
 
## Tools
 
Microsoft Excel: tables, formulas, PivotTables, PivotCharts and slicers.
 
## Files
 
- `Airline_Delay_Cause.xlsx`: data, analysis and dashboard
- `dashboard.png`: dashboard screenshot
 
## Author
 
Aagam
 
