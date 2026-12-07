# 🎬 Netflix Movies & TV Shows Dashboard (Tableau)

An interactive Tableau dashboard that analyzes Netflix's historical content catalog by country, content type, maturity rating, genre, and year added. It combines catalog-wide visualizations with individual title details to help users identify content patterns and explore the characteristics of movies and TV shows.

**[Explore the live dashboard on Tableau Public](https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix)**

<p align="center">
  <a href="https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix">
    <img src="images/dashboard-preview.png" alt="Netflix dashboard with country distribution, content ratings, movie and TV show proportions, top genres, annual additions, and title details" width="1000">
  </a>
</p>

## 📌 Project Overview

This project explores a historical dataset of **6,234 unique Netflix titles** using five core visualizations and a title information panel. The Tableau workbook contains **11 worksheets**: five analytical views and six title-level information views, combined into one dashboard.

### Analytical Objectives

- Identify countries with the highest representation in the catalog.
- Compare the distribution of movies and TV shows.
- Identify the most frequently represented maturity ratings and genre categories.
- Examine annual additions to Netflix and changes in the content mix over time.
- Explore individual titles using descriptive metadata.

## 📊 Dashboard Structure & Visualizations

### 1. Total Movies & TV Shows by Country

A filled world map displays the geographic distribution of titles using Tableau's generated latitude, longitude, and geographic geometry. Countries are shaded according to the distinct count of titles associated with their country field.

- **Fields:** `country`, `show_id`
- **Measure:** `COUNTD([show_id])`
- **Purpose:** Identify geographic concentrations within the catalog.

The workbook uses the original country field without splitting multi-country entries. Records with missing or unrecognized geographic coordinates are excluded from the map, so mapped counts do not necessarily account for every title in the dataset.

### 2. Ratings

A vertical bar chart compares the number of titles across maturity ratings, including TV-MA, TV-14, TV-PG, R, and PG-13. Titles with a missing rating are shown in a separate Null category.

- **Fields:** `rating`, `show_id`
- **Measure:** `COUNTD([show_id])`
- **Purpose:** Understand the distribution of content classifications.

### 3. Movies & TV Shows Distribution

A packed bubble chart compares the two content types. Bubble size represents the distinct title count, and labels display both the count and percentage of the total catalog.

- **Fields:** `type`, `show_id`
- **Measures:** Distinct title count and Percent of Total table calculation
- **Purpose:** Compare the relative representation of movies and TV shows.

### 4. Top 10 Genre

A horizontal bar chart ranks the ten most frequently represented genre labels using Tableau's Top N filtering.

- **Fields:** `listed_in`, `show_id`
- **Measure:** `COUNTD([show_id])`
- **Filter:** Top 10 by distinct title count
- **Purpose:** Identify the most common genre groupings in the catalog.

The chart groups titles by the complete `listed_in` value. Combined categories such as `Dramas, International Movies` are treated as separate labels rather than counted under each individual genre.

### 5. Total Movies & TV Shows by Years

A stacked area chart displays the number of movies and TV shows added to Netflix each year from 2008 through 2020.

- **Fields:** `date_added`, `type`, `show_id`
- **Measure:** `COUNTD([show_id])`, grouped by year of date added and content type
- **Filter:** Years 2008–2020
- **Purpose:** Examine annual catalog additions and changes in the content mix.

This chart uses the year a title was **added to Netflix**, not its original release year. Counts are annual, not cumulative. The 2020 data covers only the beginning of the year.

## 🎛️ Dashboard Interactivity & Filter Logic

The title information panel contains two linked dropdown filters:

| Filter | Behavior |
| --- | --- |
| **Type** | Select Movie or TV Show. The selection limits the titles available in the Title dropdown and filters the six metadata worksheets. |
| **Title** | Select an individual title from the relevant titles for the selected type. The selection filters the same six metadata worksheets. |

The panel displays the following information for the selected title:

| Metadata | Description |
| --- | --- |
| Rating | Maturity or audience classification |
| Duration | Movie runtime in minutes or number of TV show seasons |
| Release Year | Original release year |
| Date Added | Year the title was added to Netflix |
| Genre | Genre or combined genre categories |
| Description | Short synopsis of the title |

For example, selecting **TV Show → 13 Reasons Why** displays its TV-MA rating, three-season duration, 2019 release year, 2019 addition year, and genre categories.

The two dropdowns are configured to filter the title information panel only. The five aggregate charts retain their catalog-wide scope, allowing users to examine individual titles alongside overall content patterns. The annual chart has a worksheet-level year filter, but the dashboard does not expose an interactive year selector.

## 🔍 Key Findings

The following findings were checked against the included CSV and dashboard preview.

| Analytical Area | Finding |
| --- | --- |
| Content mix | Movies account for **4,265 titles (68.42%)**, compared with **1,969 TV shows (31.58%)**. |
| Geography | The United States is the largest individual country label, with **2,032 titles**, followed by India (777) and the United Kingdom (348). These counts are for exact country-field values, not all international co-productions. |
| Maturity ratings | TV-MA (2,027 titles) and TV-14 (1,698 titles) together represent approximately **59.75%** of all titles. |
| Genre groupings | Documentaries (299 titles), Stand-Up Comedy (273), and Dramas, International Movies (248) are the three leading genre labels. |
| Annual additions | Additions rose from **456 in 2016** to **1,300 in 2017**, **1,782 in 2018**, and **2,349 in 2019**, the highest annual count in this dataset. |
| Partial-year coverage | The 184 additions recorded in 2020 cover only the period through January 18, 2020. They should not be interpreted as a full-year decline. |

These findings describe the titles represented in the historical dataset, not current Netflix availability, viewing demand, or audience preferences.

## 🗂️ Dataset

- **File:** [`data/netflix_titles.csv`](data/netflix_titles.csv)
- **Format:** CSV
- **Size:** 6,234 records and 12 columns
- **Granularity:** One record per unique `show_id`
- **Release year range:** 1925–2020
- **Date added range:** January 1, 2008 to January 18, 2020 (non-missing dates)
- **Source:** Historical Netflix titles dataset. The original publisher, download link, and dataset license are not documented in the repository.

### Data Dictionary

| Field | Description | Dashboard Use |
| --- | --- | --- |
| `show_id` | Unique title identifier | Distinct title count |
| `type` | Movie or TV Show | Content comparison and filter |
| `title` | Title name | Title selection |
| `director` | Director name(s) | Included in source data |
| `cast` | Cast members | Included in source data |
| `country` | Associated country or countries | Geographic distribution |
| `date_added` | Date added to Netflix | Annual additions and title details |
| `release_year` | Original release year | Title details |
| `rating` | Maturity rating | Rating distribution and title details |
| `duration` | Runtime or number of seasons | Title details |
| `listed_in` | Genre or combined genre labels | Top 10 genres and title details |
| `description` | Short synopsis | Title details |

### Data Quality & Limitations

The CSV contains no duplicate rows or duplicate `show_id` values. Five fields have missing values:

| Field | Missing Records |
| --- | ---: |
| `director` | 1,969 |
| `cast` | 570 |
| `country` | 476 |
| `date_added` | 11 |
| `rating` | 10 |

- Missing country values and unrecognized geographic coordinates affect map coverage.
- Records without a date added are excluded from the annual chart by its year filter.
- Multi-country and multi-genre labels are not split into separate categories in the workbook.
- The dataset is a historical snapshot rather than a live feed. Its partial 2020 coverage limits year-to-year comparisons.
- The dataset does not contain viewing statistics, revenue, subscriber preferences, or licensing costs. Catalog frequency is not a measure of audience popularity or profitability.

## ⚙️ Tableau Implementation

The workbook connects to the Netflix CSV through a Tableau data source and includes an embedded Hyper (`.hyper`) extract. Its analytical views use Tableau's built-in aggregation, filtering, and geographic features.

| Technique | Implementation |
| --- | --- |
| Distinct count | `COUNTD([show_id])` counts unique titles across the five analytical views. |
| Percent of Total | A Tableau table calculation divides each content type's distinct count by the total across the two types. |
| Top N filtering | Genre labels are ranked by distinct title count and restricted to the ten leading values. |
| Date aggregation | `date_added` is grouped by year for annual additions and displayed as a year in the detail panel. |
| Geographic mapping | Generated latitude, longitude, and geometry are used to plot country-level data. |
| Linked worksheet filters | Type and Title filters are shared across the six metadata worksheets; Title shows relevant values. |
| Data extract | The packaged workbook contains a Hyper extract for local access to its data. |

The workbook uses built-in Tableau calculations and filters rather than custom calculated fields or parameters.

## 💡 Business & Analytical Relevance

The dashboard demonstrates how content metadata can support exploratory data analysis and business intelligence. A catalog analyst can use the visualizations to identify content concentrations, compare formats, examine geographic representation, and investigate how annual additions have changed.

The findings can inform further questions about catalog diversity and content planning, but additional data would be required to evaluate audience demand or the performance of a content strategy.

## 🛠️ Tools & Skills

- **Tableau Desktop / Tableau Public:** workbook development, dashboard design, and publication
- **Exploratory Data Analysis (EDA):** distributions, rankings, and historical trends
- **Data aggregation:** distinct counts, percentage calculations, and year-level aggregation
- **Interactive filtering:** linked worksheets, dependent dropdowns, and Top N filters
- **Geographic visualization:** filled maps and generated geographic fields
- **Data storytelling:** communicating catalog patterns through a consistent visual layout
- **Business intelligence:** interpreting findings and identifying analytical limitations

## 📂 Project Structure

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

| File | Purpose |
| --- | --- |
| [`README.md`](README.md) | Project documentation and findings |
| [`data/netflix_titles.csv`](data/netflix_titles.csv) | Original CSV included in the project |
| [`images/dashboard-preview.png`](images/dashboard-preview.png) | Static dashboard preview |
| [`tableau/Netflix.twbx`](tableau/Netflix.twbx) | Packaged Tableau workbook containing the workbook configuration, Hyper extract, and logo image |

## ▶️ How to Explore the Project

### Option 1: View Online

Open the [interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/rosalyn.ezeako/viz/Netflix_17688497456620/Netflix). No local Tableau installation is required.

### Option 2: Open Locally

1. Download the repository using **Code → Download ZIP**, or clone it:

   ```bash
   git clone https://github.com/Rosalyn-DSAI/Netflix-Tableau-Dashboard.git
   ```

2. Open [`tableau/Netflix.twbx`](tableau/Netflix.twbx) in Tableau Desktop 2025.2.4 or a compatible version. The workbook was saved using version 2025.2.4.
3. Explore the dashboard, underlying worksheets, filters, and data source.

The packaged workbook contains an embedded Hyper extract. If reconnecting to or refreshing the original CSV is necessary, point the data connection to `data/netflix_titles.csv`.

## 👤 Author

**Rosalyn Ezeako**

[GitHub](https://github.com/Rosalyn-DSAI) | [Tableau Public](https://public.tableau.com/app/profile/rosalyn.ezeako)

This independent project is intended for educational and portfolio purposes. It is not affiliated with Netflix.
