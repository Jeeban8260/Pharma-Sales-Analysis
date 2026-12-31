# Pharma Sales Analysis (Python + Power BI)

Analysis of daily pharmaceutical sales from 2014 to 2019. The same six business questions are answered twice, once in a Python notebook (pandas, matplotlib) and once in a Power BI dashboard, and the numbers are cross-checked against each other.

## Dataset
- Source: [Pharma Sales Data on Kaggle](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data) (`salesdaily.csv`).
- 2,106 daily rows from 2 Jan 2014 to 8 Oct 2019.
- 8 drug categories (ATC codes): M01AB, M01AE, N02BA, N02BE, N05B, N05C, R03, R06.
- The other CSV files in `Data/` (hourly, weekly, monthly) are included but not used. All results use the daily file.

## Tools
Python (pandas, matplotlib), Jupyter Notebook, Power BI Desktop (Power Query, DAX), Git and GitHub.

## Dashboard

**Overview**
![Overview](Images/03_dashboard_overview.png)

**Monthly Analysis** (Year and Month slicers with a Top 3 filter)
![Monthly Analysis](Images/04_dashboard_monthly_analysis.png)

**Respiratory Trend** (R03 by month)
![Respiratory Trend](Images/05_dashboard_respiratory_trend.png)

## Questions and Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Total sales quantity per category | N02BE 63,005, N05B 18,646, R03 11,609, M01AB 10,601, M01AE 8,205, N02BA 8,172, R06 6,108, N05C 1,250 |
| 2 | Drug with the highest total sales | N02BE, with 63,005 units (49.4% of all sales) |
| 3 | Top 3 in Jan 2015, Jul 2016, Sep 2017 | Jan 2015: N02BE 1,044, N05B 463, R03 177. Jul 2016: N02BE 652, N05B 240, M01AB 195. Sep 2017: N02BE 864, N05B 223, R03 139 |
| 4 | Drug that sold the most in 2017 | N02BE, with 9,259 units (47.7% of the 19,400 units sold that year) |
| 5 | Category with the highest average daily sales | N02BE, with 29.92 units per day |
| 6 | Do respiratory drugs (R03) sell more in specific months? | Yes. Highest in December (7.92 per day) and October (7.21), lowest in July (2.96) and August (3.10). December is about 2.7 times July |

![Total sales by category](Images/01_total_sales_by_category.png)
![R03 by month](Images/02_r03_by_month.png)

## Data Checks
- No missing values, no duplicate dates, no missing days and no negative sales values.
- The `Hour` column is not useful in the daily file, so it is ignored.
- Power BI total (127,595.50) matches the pandas total exactly. After unpivoting, the Power BI table has 16,848 rows (2,106 days x 8 categories).
- An early mismatch of 3.52 units was caused by Power BI converting N05B, N05C and R03 to whole numbers, which rounded their decimals. Changing those columns to decimal numbers fixed it.

## Key Insights
- N02BE (which includes paracetamol) makes up almost half of all sales.
- N05B is second (14.6%) and R03 is third (9.1%). N05C sells the least (1.0%).
- R03 shows a clear seasonal pattern: higher in the colder months, lowest in July and August. The data shows the pattern but cannot explain the cause.
- Data for 2019 ends on 8 Oct, so the monthly averages for November and December use 2014 to 2018 only.

## Project Structure
```
Data/        Kaggle CSV files
Notebook/    Pharma Sales Analysis.ipynb (pandas and matplotlib)
Dashboard/   Pharma Sales Dashboard.pbix (Power BI)
Images/      Charts and dashboard screenshots
```

## How to Run
1. Open `Notebook/Pharma Sales Analysis.ipynb` in Jupyter and run all cells (needs pandas and matplotlib).
2. Open `Dashboard/Pharma Sales Dashboard.pbix` in Power BI Desktop. If asked, update the file path of `salesdaily.csv` to your local `Data` folder.