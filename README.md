# Amazon Prime Video Content Analytics 

An interactive Power BI dashboard analyzing Amazon Prime Video's content catalog, covering titles, genres, ratings, release trends, and country-wise availability. Includes a Python-based data cleaning and exploratory data analysis (EDA) stage prior to dashboard development.

<img width="854" height="470" alt="dashboard-overview" src="https://github.com/user-attachments/assets/a588f0f3-f99d-4996-a7d7-2a5cdb87c977" />


## Overview

This dashboard explores Amazon Prime Video's content library to understand catalog composition, content growth over time, genre popularity, and rating distribution across markets.

## Objective

- Understand catalog composition by content type (Movies vs TV Shows)
- Track content growth trends by release year
- Identify most common genres and rating categories
- Map title availability by country
- Clean and prepare raw data using Python before visualization in Power BI

## Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Titles | 10K |
| Total Ratings (categories) | 26 |
| Total Directors | 5.77K |
| Start Date (earliest release) | 1920 |
| End Date (latest release) | 2021 |

## Dashboard Features

- **Total Titles by Country** — map view of content availability
- **Total Shows by Release Year** — area chart split by Movie and TV Show
- **Total Shows by Ratings** — bar chart across rating categories (13+, 16+, ALL, 18+, R, PG-13, 7+, Unknown)
- **Movies and TV Shows** — donut chart showing content type split (Movies 80.82 percent, TV Shows 19.18 percent)
- **Total Shows by Genres** — top genres including Drama, Comedy, Drama/Suspense, Comedy/Drama, Animation/Kids, Documentary, Kids, Action/Drama

## Data Cleaning and EDA (Python)

Before building the Power BI dashboard, the raw dataset was cleaned and explored using Python (notebook: `python/AmazonPrimeEDA.ipynb`). This step included:

- Converting `date_added` to datetime and extracting added month and added year
- Removing duplicate rows and checking for duplicate show IDs
- Standardizing text fields with inconsistent spacing (country, director)
- Filling missing values in rating, country, director, and cast with "Unknown"
- Exploratory analysis: value counts for type, rating, country, genres (listed_in), release year, and director
- Identifying earliest and latest release years, and counts of unique countries, genres, directors, and ratings
- Visualizing titles released by year with a line plot
- Exporting the cleaned dataset to `AmazonPrime_Cleaned.csv` for use as the Power BI data source

Libraries used: pandas, matplotlib

## Tools Used

- Python (pandas, numpy, matplotlib, seaborn) — data cleaning and EDA
- Power BI Desktop — data modeling, DAX measures, dashboard design
- Power Query — additional transformation within Power BI


## How to Use

1. Clone or download this repository
2. Run `AmazonPrimeEDA.ipynb` to see the cleaning and EDA process (optional, cleaned data is already provided)
3. Open `AmazonPrime_Dashboard.pbix` in Power BI Desktop
4. Refresh the data source if prompted (point it to `data/AmazonPrime_Cleaned.csv`)

## Insights

- Movies make up 80.82 percent of the catalog, compared to 19.18 percent for TV Shows.
- Content additions grew sharply after the 2000s, with a steep spike in recent years.
- Drama is the single largest genre by a wide margin, followed by Comedy.
- The 13+ rating category has the highest number of titles, followed by 16+.
- North America shows the highest concentration of available titles on the map view.

## Author

Ananya Jare


