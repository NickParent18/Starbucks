# Starbucks Location Analysis: New Jersey

A Quantitative Decision Making (QDM) project at Seton Hall University. It compares three New Jersey markets for a possible new Starbucks location: **Jersey City, Hoboken, and New Brunswick**. The cities are compared on population, income, age, existing coffee-shop competition, and commercial rent.

## Team

| Team member | Charts |
|-------------|--------|
| Angelina | 1–2: Population |
| Julie | 3–4: Household income |
| Avery | 5–6: Median age and population forecast |
| Elizabeth | 7–8: Income forecast and existing Starbucks locations |
| Gabe | 9–10: Coffee shop competition |
| Nick | 11–13: Commercial rent |

## Charts

| # | Chart | Workbook |
|---|-------|----------|
| 1 | Population Comparisons (bar chart, one page per year) | `tableau/Population Charts.twb` (dashboard: Population Charts) |
| 2 | Population Over Time | `tableau/Population Charts.twb` |
| 3 | Median Household Income by Market (2024) | `tableau/charts3and4.twb` |
| 4 | Income Trends | `tableau/charts3and4.twb` |
| 5 | Median Age Comparison | `tableau/Quan Project Charts 5 and 6.twbx` |
| 6 | Population Forecast | `tableau/Quan Project Charts 5 and 6.twbx` |
| 7 | Median Household Income Forecast (2015–2027) | `tableau/Starbucks_Location_Analysis_NJ.twbx` |
| 8 | Existing Starbucks Locations | `tableau/Starbucks_Location_Analysis_NJ.twbx` |
| 9 | Coffee Shop Competition by City | `tableau/Starbucks Analysis 9-10.twb` |
| 10 | Coffee Shop Competition per 10,000 Residents (2024) | `tableau/Starbucks Analysis 9-10.twb` |
| 11 | Average Commercial Rental Rates by City | `tableau/QDM Project Charts 11-13 (1).twbx` |
| 12 | Commercial Rent vs Household Income | `tableau/QDM Project Charts 11-13 (1).twbx` |
| 13 | Estimated Annual Rent for a 1,500 SF Starbucks | `tableau/QDM Project Charts 11-13 (1).twbx` |

## Data

The main dataset is `Starbuck Location Analysis 1 (1).xlsx` in the top folder of this repo. Each tab is also saved as a CSV in `data/csv/` so it can be viewed on GitHub.

| File | Contents |
|------|----------|
| `city_data.csv` | Population, median household income, and median age by city and year (2015–2024) |
| `competition_data.csv` | 110 coffee shops (Starbucks and other cafés) with coordinates, from OpenStreetMap |
| `rental_data.csv` | Average retail rent per square foot, listing counts, and estimated annual rent for 1,500 SF, with source URLs (Realmo, CityFeet) |
| `decision_matrix.csv` | 2024 summary by city: population, median income, median age, café count, rent per SF, cafés per 10,000 residents |
| `median_household_income_2015_2027.csv` | Historical and forecast median household income (used in Chart 7) |
| `starbucks_locations_nj.csv` | Existing Starbucks stores and expansion opportunity zones (used in Chart 8) |

## Opening the workbooks

- **Packaged workbooks (`.twbx`)** have the data bundled inside and open directly in Tableau.
- **The `.twb` workbooks** (charts 1–4 and 9–10) were saved on team members' computers, so they point to local file paths. When Tableau asks for the data source, choose `Starbuck Location Analysis 1 (1).xlsx` from this repo.

## Tools

Tableau Desktop 2026.2 and Microsoft Excel.
