# Netflix Content Strategy Analysis

> A data-driven analysis of Netflix's catalog composition, regional content patterns, catalog freshness, and content-format strategy.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy

---

## Executive Summary

This project analyzes 8,807 Netflix movie and TV-show listings to understand how the catalog differs by content format, country, genre, rating, and time.

The analysis finds that:

- **Movies represent 69.6%** of the catalog, while TV Shows represent 30.4%.
- Netflix's catalog additions expanded sharply during **2016–2019**, while the Movie/TV mix did not show a sustained shift toward TV Shows.
- Content-type mix varies materially across countries, supporting a **regional rather than one-size-fits-all** content strategy.
- **India has a 3-year median acquisition lag**, the largest among the analyzed top markets.
- Mature ratings, particularly **TV-MA and TV-14**, account for a large share of the catalog.
- Historical TV-show additions are highest in **December and July**, but this is a catalog-release pattern—not evidence of the best launch timing because viewer engagement data is unavailable.

### Core recommendation

Prioritize **catalog freshness in India**, while using country-specific content patterns to guide regional strategy. Treat release timing as a signal to investigate further rather than as a proven demand-based recommendation.

> **Interpretation guardrail:** This dataset describes Netflix's catalog supply, not viewer behavior. It cannot establish audience demand, engagement, revenue impact, or causality.

---

## Business Problem

Netflix needs to decide:

1. Which types of content should receive strategic attention?
2. Should content strategy differ across countries?
3. Where are there opportunities to improve catalog freshness?
4. How has the Movie/TV Show mix evolved over time?
5. Which findings can be translated into actionable business decisions?

The analysis uses Netflix's catalog as evidence and deliberately separates **what Netflix carries** from **what audiences prefer or watch**.

---

## Business Questions

The analysis addresses the following questions:

1. What type of content is available across different countries?
2. How has the number of movies released changed over time?
3. How does the Netflix catalog compare between Movies and TV Shows?
4. When does Netflix historically add the most TV Shows?
5. Which actors and directors are most frequently associated with each format?
6. Has Netflix shifted its catalog toward TV Shows in recent years?
7. Which genres and ratings are concentrated in different countries?
8. How fresh is Netflix's catalog when titles are added?
9. Are country and content type statistically associated?

---

## Key Project Metrics

| Metric | Value |
|---|---:|
| Titles analyzed | **8,807** |
| Movies | **6,131 (69.6%)** |
| TV Shows | **2,676 (30.4%)** |
| Countries represented | **748** |
| Genres represented | **42** |
| Median acquisition lag — India | **3 years** |
| Missing director records | **2,634 (29.91%)** |
| Missing country records | **831 (9.44%)** |

These are descriptive metrics from the dataset, not Netflix financial or customer KPIs.

---

## Key Insights

### 1. Movies remain the dominant format

Movies account for **69.6%** of the catalog versus **30.4%** for TV Shows.

Although TV Shows expanded substantially in absolute volume, their share of annual catalog additions did not show a sustained upward trend. Between 2015 and 2020, TV Shows represented approximately 25%–41% of annual additions, with 31.7% in both 2015 and 2020.

**Business meaning:** The evidence supports scaling both formats rather than assuming that Netflix has structurally pivoted from Movies to TV Shows.

---

### 2. Netflix experienced a major catalog expansion period

Annual additions increased from **82 titles in 2015 to 2,016 in 2019**.

**Business meaning:** The 2016–2019 period represents a major catalog expansion phase and provides useful historical context when interpreting later content patterns.

---

### 3. Content strategy varies by country

India is strongly Movie-skewed, while Japan and South Korea are the only top-10 markets in the analysis where TV Shows outnumber Movies.

A chi-square analysis found a statistically significant association between country and content type:

- χ² = **803.52**
- degrees of freedom = **9**
- p < **0.001**

**Business meaning:** The catalog evidence supports regional differentiation rather than assuming one uniform content mix across markets.

> The statistical test establishes association in the analyzed data; it does not establish causality or viewer demand.

---

### 4. India has the largest observed catalog freshness gap

Median acquisition lag—the difference between release year and the year a title was added to Netflix—is **3 years for India**, compared with approximately 0–2 years across the other top markets analyzed.

**Business meaning:** Improving the speed at which relevant content reaches the Indian catalog is a concrete opportunity worth investigating.

The dataset alone cannot establish whether licensing, distribution, release strategy, or another factor causes the lag.

---

### 5. Mature ratings dominate the catalog

TV-MA and TV-14 represent a large share of Netflix's catalog, indicating a strong mature-audience orientation in the catalog.

**Business meaning:** Netflix should understand whether the current balance aligns with its target audience strategy before materially changing the content mix.

---

### 6. Metadata quality is itself an analytical finding

The dataset contains:

- **2,634 titles without director information**
- **831 titles without country information**

These fields are retained as explicit `unknown_*` categories rather than silently dropped.

**Business meaning:** Improving metadata quality at ingestion would improve the reliability of downstream regional, director, and catalog analyses.

---

## Business Recommendations

| Priority | Recommendation | Evidence | KPI / Decision Metric |
|---|---|---|---|
| **R1** | Prioritize catalog freshness in India | 3-year median acquisition lag | Median India acquisition lag |
| **R2** | Use regional content specialization | Significant country × content-type association | Regional content mix by market |
| **R3** | Treat TV growth as proportional scaling, not a format pivot | TV share remained broadly stable despite catalog growth | TV : Movie share of annual additions |
| **R4** | Review the family-content mix deliberately | Family ratings form a smaller share of the catalog | % of catalog in TV-Y / TV-Y7 / G / PG |
| **R5** | Improve metadata at ingestion | 29.91% missing director and 9.44% missing country | % titles with unknown director/country |
| **R6** | Treat release timing as a data-readiness signal | December and July have high historical TV-show additions | Pair catalog cadence with engagement data before acting |

### Priority logic

The recommendations are prioritized using analyst-assigned impact and implementation-effort scores. These scores are **prioritization estimates**, not measured financial impact.

The first priority is catalog freshness in India because it is directly measurable from the available data and does not require assuming that more production automatically creates more business value.

---

## Dataset

**Source:** [Netflix Movies and TV Shows — Shivam Bansal, Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

The dataset contains Netflix movie and TV-show listings with fields including:

- `show_id`
- `type`
- `title`
- `director`
- `cast`
- `country`
- `date_added`
- `release_year`
- `rating`
- `duration`
- `listed_in`
- `description`

The dataset used in this project contains **8,807 titles** and represents a catalog snapshot associated with the mid-2021 version of the dataset.

### Dataset considerations

The dataset was collected from **Flixable**, a third-party Netflix search engine, rather than being an official Netflix internal export.

Its catalog reflects a historical snapshot and should not be interpreted as Netflix's current catalog or current strategy.

The Kaggle dataset page lists the dataset license as **CC0: Public Domain**. The repository still attributes the dataset to Shivam Bansal and links to the original source.

---

## Data Preparation

### Data quality checks

The raw dataset contained missing values in:

- `director`: 2,634
- `country`: 831
- `cast`: 825
- `date_added`: 10
- `rating`: 4
- `duration`: 3

### Cleaning decisions

- Checked for duplicate rows.
- Converted `date_added` to datetime.
- Derived `year_added` and `month_added`.
- Investigated and corrected a **rating ↔ duration data-entry swap affecting three rows** instead of blindly imputing those values.
- Filled categorical metadata gaps with explicit `unknown_*` labels so missingness remained visible.
- Converted appropriate categorical fields to `category`.
- Split multi-value fields into analytical long-format DataFrames using `explode()`.
- Created separate numeric duration fields:
  - `duration_minutes` for Movies
  - `seasons` for TV Shows
- Created `acquisition_lag = year_added - release_year`.

### Multi-value fields

The following fields were unnested for analysis:

- `cast`
- `country`
- `listed_in`
- `director`

This prevents comma-separated combinations from being treated as single categories.

### Outlier treatment

Outliers were checked using the IQR method.

They were retained because extreme values such as short-form movies and long-running TV shows can represent legitimate catalog content rather than data errors.

---

## Analytical Approach

```text
Business Problem
      ↓
Data Understanding
      ↓
Data Quality Assessment
      ↓
Data Cleaning & Root-Cause Investigation
      ↓
Feature Engineering
      ↓
Non-Graphical Analysis
      ↓
Univariate Analysis
      ↓
Bivariate / Multivariate Analysis
      ↓
Statistical Validation
      ↓
Business Insights
      ↓
Recommendations & KPI Tracking
```

### Statistical analysis

A chi-square test of independence was used to assess the relationship between country and content type.

The result was statistically significant in the analyzed contingency table.

The result is interpreted as **association**, not causation or predictive performance.

---

## Key Visualizations

The full set of visualizations is available in the notebook. The GitHub repository will surface only the strongest business-facing visuals here:

1. **Catalog composition — Movies vs TV Shows**
2. **Content additions over time**
3. **Country × content type**
4. **Acquisition lag by country**
5. **Genre × country content matrix**
6. **Recommendation prioritization matrix**

Each visualization should be read as evidence for a specific business question rather than as a standalone chart.

---

## Limitations

This analysis has several important limitations:

### 1. Supply-side data only

The dataset describes what Netflix carries. It does not contain:

- watch time
- viewer ratings
- completion rate
- subscriber growth
- churn
- revenue
- production budget
- engagement

Therefore, catalog volume should not be interpreted as audience demand.

### 2. Historical snapshot

The dataset represents a historical snapshot associated with the mid-2021 version of the source. Netflix's catalog and strategy may have changed materially since then.

### 3. Country metadata

`country` represents production/licensing metadata. It does not represent where viewers actually watched a title.

### 4. Missing metadata

Unknown director and country values are retained because removing them could distort group-level analysis.

### 5. No causal inference

Observed relationships do not establish that one variable caused another.

---

## Future Analysis

The strongest next steps would be:

1. Join the catalog data with IMDb/TMDb ratings and audience-related measures to distinguish **catalog supply from content performance**.
2. Add subscriber, watch-time, completion, and retention data to evaluate recommendations using demand-side KPIs.
3. Automate the ingestion → cleaning → analysis → reporting workflow so freshness and metadata-quality metrics can be monitored over time.
4. Extend statistical analysis to other regional relationships such as genre × country and rating × country.

---

## Repository Structure

```text
netflix-content-strategy-analysis/
│
├── README.md
├── data/
│   └── README.md
├── notebooks/
│   └── Netflix_Content_Strategy_Analysis.ipynb
├── reports/
│   └── Netflix_Content_Strategy_Analysis.pdf
├── images/
│   ├── content-mix.png
│   ├── content-trends.png
│   ├── country-content-type.png
│   ├── acquisition-lag.png
│   ├── genre-country.png
│   └── recommendation-priority.png
├── outputs/
│   └── README.md
├── requirements.txt
└── .gitignore
```

---

## Tools

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **SciPy**
- **Jupyter Notebook**

SQL and Tableau were not used in this project.

---

## Author

**Pragatheswaran**

Data Analytics / Data Science Portfolio Project
