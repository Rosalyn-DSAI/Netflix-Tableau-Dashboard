# Netflix Movies & TV Shows Dashboard | Tableau

An interactive Tableau dashboard exploring Netflix's historical content catalog across countries, content types, ratings, genres, and years of addition to the platform.

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix)**

<p align="center">
  <a href="https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix">
    <img src="images/dashboard-preview.png" alt="Netflix Movies and TV Shows Dashboard" width="1000">
  </a>
</p>

## Project Overview

This project analyzes 6,234 Netflix titles to understand the composition, geographic distribution, and historical growth of its content catalog. The dashboard combines five visualizations with an interactive panel for exploring individual movies and TV shows.

From a business perspective, the analysis helps identify concentrations and gaps in the catalog, understand the balance of available content, and raise questions for future content planning.

## Dashboard Structure & Analytical Insights

### 1. Global Distribution of Movies and TV Shows

The world map shows how Netflix titles are distributed across countries, with darker shading representing higher title counts.

- **Key insight:** The United States is the most represented individual country label (2,032 titles), followed by India (777) and the United Kingdom (348).
- **Business relevance:** Identifying geographic concentrations can help content teams assess the representation of different countries and explore opportunities to diversify the catalog.

### 2. Content Ratings

A bar chart compares the number of titles across age and maturity classifications, such as TV-MA (mature audiences) and TV-14 (content potentially unsuitable for children under 14).

- **Key insight:** TV-MA and TV-14 are the leading ratings, accounting for approximately 60% of the catalog combined.
- **Business relevance:** Understanding the rating distribution helps assess the availability of content for different age groups and identify opportunities to broaden the range of content offered.

### 3. Movies vs. TV Shows

A bubble chart compares the number and percentage of movies and TV shows in the catalog.

- **Key insight:** Movies account for 68.42% (4,265 titles), while TV shows account for 31.58% (1,969 titles).
- **Business relevance:** Understanding the balance between movies and TV shows can support discussions about content variety and future investment in different formats.

### 4. Top 10 Genres

A horizontal bar chart ranks the ten most frequently represented genre categories and genre combinations.

- **Key insight:** Documentaries (299 titles) and Stand-Up Comedy (273 titles) are the leading genre labels, followed by Dramas, International Movies (248 titles).
- **Business relevance:** The rankings help identify well-represented content categories and areas to investigate for potential catalog expansion.

### 5. Annual Movies and TV Shows Added

A stacked area chart shows how many movies and TV shows were added to Netflix each year between 2008 and 2020.

- **Key insight:** Annual additions increased from 456 titles in 2016 to 2,349 in 2019, the highest annual count in the dataset.
- **Business relevance:** Tracking additions over time helps reveal periods of catalog expansion and changes in the balance of movies and TV shows.

## Dashboard Interactivity

The title information panel allows users to explore individual titles using two linked dropdowns:

- **Type:** Select Movie or TV Show to narrow the list of available titles.
- **Title:** Select a title to display its rating, duration, original release year, year added to Netflix, genre, and description.

These selections update the information panel without changing the five catalog-wide visualizations, allowing users to explore individual titles alongside broader content trends.

## Dataset & Interpretation

- **Dataset:** [`netflix_titles.csv`](data/netflix_titles.csv)
- **Size:** 6,234 titles and 12 columns
- **Original release years:** 1925–2020
- **Dates added to Netflix:** January 2008 to January 2020

The dataset ends on January 18, 2020, so the lower count in 2020 does not establish a decline in annual additions. Country and genre combinations are retained as recorded, and missing country information limits map coverage. The original dataset source is not documented in the repository.

These findings describe catalog composition, not viewer preferences, streaming popularity, revenue, or current Netflix availability. Additional data would be needed to make investment or content acquisition decisions.

## Tools & Skills

- Tableau Desktop and Tableau Public
- Exploratory data analysis (EDA) and business intelligence
- Dashboard design, interactive filtering, and geographic visualization
- Distinct counts, percentage calculations, and Top N filtering
- Data interpretation and communication of business insights

## Project Structure

```text
Netflix-Tableau-Dashboard/
├── .gitattributes
├── README.md
├── data/
│   └── netflix_titles.csv
├── images/
│   └── dashboard-preview.png
└── tableau/
    └── Netflix.twbx
```

## How to Explore the Project

- **Online:** Open the [Tableau Public dashboard](https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix).
- **Locally:** Download the repository and open [`tableau/Netflix.twbx`](tableau/Netflix.twbx) in Tableau Desktop 2025.2.4 or a compatible version. The packaged workbook includes a data extract.

---

**Rosalyn Ezeako** | [GitHub](https://github.com/Rosalyn-DSAI) | [Tableau Public](https://public.tableau.com/app/profile/rosalyn.ezeako)
