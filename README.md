# Airbnb NYC Data Analysis | Tableau

## Project Overview

An interactive Tableau dashboard that explores Airbnb listings in New York City to identify patterns in pricing, customer ratings, reviews, property types and accommodation capacity.

## Tools and Skills

- Tableau
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Calculated Fields
- Data Visualization and Interactive Dashboard Development

## Dataset

| Detail | Value |
|---|---|
| Original records | 30,475 |
| Original columns | 12 |
| Records after duplicate removal | 30,458 |
| Dashboard listings | 30,323 |
| Host joining years | 2008–2015 |
| Location | New York City |

## Data Cleaning

- Removed 17 duplicate records and corrected a column name.
- Converted ZIP codes to text and flagged three non-New York ZIP codes.
- Retained missing ratings (approximately 27%) as null values rather than estimating them.
- Excluded 135 listings priced above $1,000 from the price analysis.
- Created Host Since Year, Property Group, Price Band and Rating Category fields.

## Dashboard Preview

<!-- Upload a dashboard screenshot named dashboard.png to the repository root, then uncomment the following line:
![Airbnb NYC Dashboard](dashboard.png)
-->

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Listings | 30,323 |
| Average Price | $154.70 |
| Average Rating | 92.0 |
| Total Reviews | 365,945 |
| Total Beds | 46,030 |

## Dashboard Visualizations

| Chart | Purpose |
|---|---|
| Avg Price by Year | Compares average listing prices by host joining year. |
| Avg Price by Zip | Identifies higher- and lower-priced ZIP codes. |
| Beds by Region | Compares accommodation capacity across boroughs. |
| Property vs Room Type | Explores the distribution of property and room types. |
| Ratings vs Reviews | Explores ratings and review activity. |
| Top Regions by Rating | Compares customer ratings across boroughs. |

The dashboard contains 11 worksheets: six charts and five KPI cards. Interactive filters include property type, room type, area, year and price range. Chart interactions allow users to explore related visualizations.

## Key Findings

- Brooklyn recorded the highest average rating of 92.4.
- Manhattan and Brooklyn recorded 24,033 and 18,118 beds respectively.
- ZIP code 10007 had the highest reported average price of $304, while ZIP code 11434 averaged $63.
- Apartments accounted for approximately 89% of listings.
- Entire homes averaged approximately $221, compared with $92 for private rooms and $81 for shared rooms.
- Ratings were similar across room types despite substantial price differences.
- Listings associated with hosts joining in 2008 averaged $171, compared with $140 for hosts joining in 2015.

## Limitations

- The dataset is historical and does not represent current Airbnb market conditions.
- Missing ratings may affect comparisons.
- Host joining year is not the date of a historical price observation; the year chart does not establish that market prices fell over time.
- The 2008 cohort contains only 38 listings.
- Bed counts represent accommodation capacity, not real-time booking availability.
- Ratings and reviews comparisons do not establish causation.

## How to Open the Dashboard

1. Download the Tableau workbook from this repository once uploaded.
2. Open it using Tableau Desktop or a compatible Tableau application.
3. If using a `.twb` workbook, reconnect the original data source when prompted. A packaged `.twbx` workbook is preferable for sharing.
4. Open the Airbnb NYC Dashboard and explore the filters and charts.

<!-- Add your published Tableau Public dashboard URL here when available. -->

## Author

**Ivin Ivans**  
Data Analyst | [LinkedIn](https://www.linkedin.com/in/ivin-ivans) | [Portfolio](https://ivinivans.github.io/IvinIvansportfolio)
