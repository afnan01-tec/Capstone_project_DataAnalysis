# NYC Restaurant Inspection Analysis

An end-to-end analysis of New York City restaurant inspection records. The project cleans violation-level data, studies inspection outcomes in Python, and presents the results in a Power BI dashboard.

## Project question

Where do poor inspection results occur most often, which violations recur, and how do results differ by borough, cuisine, and year?

## At a glance

| Measure | Result |
|---|---:|
| Cleaned inspections | 93,132 |
| Restaurants represented | 27,360 |
| Scored initial cycle inspections | 46,768 |
| Initial inspections scoring 14 or more | 39.6% |
| Median initial inspection score | 12 |

The analysis uses an inspection-level table rather than treating every violation row as a separate inspection. Unless noted otherwise, comparisons below use scored **Cycle Inspection / Initial Inspection** records. A poor result is a score of 14 or more; lower scores are better.

## Charts

### Poor results by borough

Staten Island has the highest poor-result rate (44.7%), followed by Queens (42.8%). Manhattan has the lowest rate (37.7%).

![Share of scored initial inspections with a score of 14 or more, by borough](images/poor-results-by-borough.png)

### Poor results by cuisine

The chart compares the eight lowest and eight highest cuisine groups with at least 300 scored initial inspections. Donuts are lowest (17.9%); Indian (63.3%) and Thai (59.6%) are highest.

![Poor-result rates for the eight lowest and eight highest cuisine groups](images/poor-results-by-cuisine.png)

### Most frequent critical violations

Counts are violation rows flagged as critical, not unique inspections.

![Eight most frequent critical violation codes](images/top-critical-violations.png)

### Poor results over time

The rate was 35.8% in 2023 and remained around 40% in 2024-2026.

![Share of scored initial inspections with a score of 14 or more, by year](images/poor-results-by-year.png)

## Key findings

- Scores are right-skewed: the mean initial score is 17.4, while the median is 12.
- Borough poor-result rates range from 37.7% to 44.7%. Cuisine groups with at least 300 inspections range from 17.9% to 63.3%. These are descriptive differences, not evidence that borough or cuisine causes an outcome.
- Critical violation rows most often involve food protection, cold and hot food temperature control, food-contact surface sanitation, and mice. Codes 06C, 02G, 06D, and 02B are the four most frequent in the included snapshot.
- Poor-result rates increased from 35.8% in 2023 to 40.3% in 2024, 39.6% in 2025, and 40.7% in 2026.
- In 15,539 paired initial-to-reinspection visits, the median score fell from 25 to 13; 80.1% of follow-up scores were lower than their paired initial score.
- Among scored inspection records marked closed, the median score is 54 versus 13 overall. Closed records average 4.2 critical violations versus 1.9 across all scored inspections.

For the reinspection comparison, each scored cycle reinspection is paired with the most recent preceding scored initial cycle inspection for that restaurant. Closure comparisons cover all inspection types and are descriptive associations.

## Data and method

**Source:** [DOHMH New York City Restaurant Inspection Results](https://catalog.data.gov/dataset/dohmh-new-york-city-restaurant-inspection-results), published by the NYC Department of Health and Mental Hygiene via NYC Open Data. The included snapshot was collected on December 27, 2026.

The raw file contains one row per violation, so an inspection can span several rows. The notebook:

1. Removes exact duplicate rows and standardizes column names.
2. Parses inspection and grade dates and excludes `01/01/1900` placeholder records.
3. Marks borough `0` and blank cuisine as `Unknown`; sets invalid `(0, 0)` coordinates to missing.
4. Groups violation rows by restaurant, inspection date, and inspection type after checking that inspection-level fields do not conflict.
5. Adds inspection year, score band, closure indicator, total violations, and critical-violation count.
6. Validates the inspection IDs, dates, scores, and violation totals before exporting the cleaned table.

Blank scores and grades are preserved rather than imputed, and high scores are retained. The raw dataset has 296,214 rows; after cleaning and excluding placeholder inspections, 291,827 violation rows contribute to the 93,132 inspection records.

## Recommendations

- Offer supportive food-safety training to cuisine groups with consistently high poor-result rates; investigate operational causes before targeting interventions.
- Provide practical temperature logs and cleaning checklists for food-contact surfaces.
- Make routine pest-proofing checks part of food-safety support.
- Review inspection support and local operating conditions in Staten Island and Queens.
- Help restaurants prepare before their initial inspection, and monitor poor-result rates over time to assess whether support is working.

## Power BI dashboard

The dashboard uses all inspection types and includes Year, Borough, and Cuisine filters. Its totals can differ from the EDA, which focuses on scored initial cycle inspections.

| Page | Contents |
|---|---|
| Executive Overview | Headline totals, inspection trend, grades, and borough comparison |
| Borough & Cuisine | Inspections by borough, average score by cuisine, and critical violations |
| Violations & Risk Analysis | Critical violations, score bands, and inspection actions |
| Trends & Outcomes | Monthly and yearly trends, grades, inspection types, and closures |

Open [`powerbi/dashboard.pbix`](powerbi/dashboard.pbix) in Power BI Desktop. Update its data source path to `data/nyc_restaurant_inspections_cleaned.csv` if needed, then refresh.

## Reproduce the analysis

The cleaned inspection CSV is included in `data/`. The raw CSV is intentionally excluded from Git because it is about 159.6 MB, above GitHub's regular 100 MB file limit. To rebuild the cleaned table, download the source data from the link above and save it as `data/nyc_restaurant_inspections_raw.csv`.

The source dataset can change over time, so a fresh download may produce different totals from the included cleaned snapshot and charts.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook notebook/NYC_Restaurant_Inspection_Data_Analysis.ipynb
```

Run all notebook cells from top to bottom. It reads the raw CSV from `data/`, exports the inspection-level CSV and compressed cleaned violation data to `data/`, and saves the charts under `images/`.

## Limitations

- The portal's recent-history coverage and the under-representation of closed businesses limit historical and closure analyses.
- Violations describe what an inspector observed during a visit; they are not a continuous measure of restaurant conditions.
- The data does not include restaurant size, staffing, or customer volume.
- The comparisons are descriptive; no significance testing or predictive modeling was performed.

## Repository structure

```text
data-analysis-capstone/
|-- .gitignore
|-- data/
|   `-- nyc_restaurant_inspections_cleaned.csv
|-- images/
|   |-- poor-results-by-borough.png
|   |-- poor-results-by-cuisine.png
|   |-- poor-results-by-year.png
|   `-- top-critical-violations.png
|-- notebook/
|   `-- NYC_Restaurant_Inspection_Data_Analysis.ipynb
|-- powerbi/
|   `-- dashboard.pbix
|-- README.md
`-- requirements.txt
```
