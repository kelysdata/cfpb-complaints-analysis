# Consumer Financial Complaints
## Compliance Risk & Trend Analysis

**2025 | CFPB Consumer Complaint Database | Python & Power BI Data Analytics Project**

## Project Overview

This project analyzes 457,367 consumer financial complaints to identify complaint trends, potential compliance risk indicators, operational inefficiencies, and opportunities for improving consumer protection.

Using Python, statistical analysis, data visualization, and interactive Power BI reporting, the project transforms raw complaint data into actionable business insights and strategic recommendations.

The analysis focuses on three financial product categories:

- Debt collection
- Credit card
- Checking or savings account

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Complaints | 457,367 |
| Financial Product Categories | 3 |
| Analysis Period | January–December 2025 |
| Timely Response Rate | 98.00% |
| Overall Relief Rate | 25.31% |
| Monetary Relief Rate | 4.53% |
| Non-Monetary Relief Rate | 20.78% |
| Median Forwarding Time | 10.8 minutes |
| Complaints Forwarded Within 24 Hours | 92.16% |

## Business Objectives

- Identify the most common consumer complaints.
- Analyze complaint trends over time.
- Evaluate company response patterns.
- Identify potential compliance risk indicators.
- Compare complaint outcomes across financial products and companies.
- Evaluate complaint forwarding efficiency.
- Develop actionable business insights and strategic recommendations.

## Data Source

**Consumer Financial Protection Bureau (CFPB)**

Consumer Complaint Database

[Official CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)

The dataset includes complaints received during 2025 across three selected financial product categories.

| Dataset Characteristic | Description |
|---|---|
| Original Records | 457,367 |
| Original Variables | 15 |
| Engineered Features | 10 |
| Final Variables | 25 |
| Duplicate Complaint IDs | 0 |
| Remaining Missing Values | 0 |

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI Desktop
- Power Query (M)
- DAX (Data Analysis Expressions)
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
cfpb-complaints-analysis/
│
├── dashboard/
│   ├── 01_executive_overview.png
│   ├── 02_company_performance_analysis.png
│   ├── CFPB_Complaints_Dashboard_2025.pbix
│   └── CFPB_Complaints_Dashboard_2025.pdf
├── data/
│   ├── raw/
│   └── processed/
├── visualizations/
├── .gitignore
├── cfpb_complaints_analysis.ipynb
├── README.md
└── requirements.txt
```

Raw and processed datasets are stored locally
and excluded from version control.

The dashboard directory contains the interactive Power BI report, PDF export, and report screenshots. The PBIX file includes the imported analytical dataset.

## Analytical Methodology

The project follows a structured end-to-end
data analytics workflow.

| Stage | Description |
|---|---|
| Data Loading | Import the original dataset |
| Initial Data Exploration | Examine data structure and quality |
| Data Cleaning | Handle missing values and validate records |
| Feature Engineering | Create 10 analytical features |
| Exploratory Data Analysis | Identify patterns and relationships |
| Data Visualization | Communicate analytical findings |
| Business Insights | Develop strategic recommendations |
| Final Validation | Verify dataset integrity |
| Dataset Export | Export the cleaned dataset for Power BI |
| Data Modeling | Configure data types in Power Query and create DAX measures |
| Interactive Reporting | Build and test two Power BI report pages |

## Data Cleaning and Quality Assurance

The data preparation process included:

- Duplicate record detection.
- Complaint ID uniqueness validation.
- Missing value identification and treatment.
- Date format validation.
- Categorical variable inspection.
- Forwarding time validation.
- Final dataset integrity checks.

All 457,367 original records were preserved
throughout the data preparation process.

## Feature Engineering

Ten additional analytical features were
created to support the analysis.

| Feature | Purpose |
|---|---|
| year | Annual analysis |
| month | Monthly analysis |
| month_name | Readable month labels |
| quarter | Quarterly analysis |
| year_month | Time-series analysis |
| forwarding_time_hours | Complaint forwarding duration |
| timely_response_flag | Timely response measurement |
| monetary_relief_flag | Monetary relief measurement |
| non_monetary_relief_flag | Non-monetary relief measurement |
| overall_relief_flag | Combined relief measurement |

These engineered features support temporal
analysis, operational performance measurement,
and complaint outcome comparisons.

## Complete Analysis

The complete analytical workflow, Python code,
statistical calculations, visualizations,
and business recommendations are available
in the project notebook:

[View the Jupyter Notebook](cfpb_complaints_analysis.ipynb)

## Interactive Power BI Dashboard

The Python analysis was extended into a two-page interactive Power BI report using the same 457,367 cleaned complaint records. Power Query was used to configure data types and preserve the original UTC date and time values. DAX measures calculate complaint volume and response and relief rates dynamically.

### Page 1 — Executive Overview

Provides a high-level view of complaint trends, product distribution, common complaint issues, and consumer relief outcomes.

- Four KPI cards: total complaints, timely response rate, monetary relief rate, and overall relief rate.
- Monthly complaint trends.
- Top 10 complaint issues.
- Complaint volume by financial product.
- Monetary and non-monetary relief by product.

![Executive Overview](dashboard/01_executive_overview.png)

### Page 2 — Company Performance Analysis

Supports company-level benchmarking through complaint volume and response and relief metrics.

- Company performance matrix with complaint counts and response and relief rates.
- Top 10 companies by complaint volume.
- Overall and monetary relief rates for the top 10 companies by complaint volume.

![Company Performance Analysis](dashboard/02_company_performance_analysis.png)

### Interactive Features

- Date range, state, and financial product slicers on both pages.
- Dynamic KPI measures and visual cross-filtering or highlighting.
- Reset Filters buttons using Power BI bookmarks.
- Validation of the imported record count against the Python dataset.

Company comparisons reflect reported complaint outcomes, not market-share-adjusted performance or verified regulatory violations.

### View or Download the Report

- [View the dashboard PDF](dashboard/CFPB_Complaints_Dashboard_2025.pdf) — static preview of both pages.
- [Download the Power BI report (.pbix)](dashboard/CFPB_Complaints_Dashboard_2025.pbix) — open in Power BI Desktop to explore the interactive report.

The PDF and screenshots are static previews; scrolling and interactive filtering are available in the PBIX report.

## Key Findings and Data Visualizations

### 1. Complaint Volume by Financial Product

Debt collection accounted for 61.92% of all
analyzed complaints, followed by credit cards
(19.67%) and checking or savings accounts
(18.41%).

![Complaints by Financial Product](visualizations/01_complaints_by_product.png)

### 2. Most Common Consumer Complaint Issues

Attempts to collect debt not owed represented
the most frequently reported issue, accounting
for 115,682 complaints and 25.29% of the dataset.

![Top 10 Complaint Issues](visualizations/02_top_10_complaint_issues.png)

### 3. Monthly Complaint Trends

January recorded the highest complaint volume
with 51,270 complaints, while February recorded
the lowest volume with 28,696 complaints.

Complaint volume increased by 15.99% in December
compared with November.

![Monthly Complaint Trends](visualizations/03_monthly_complaint_trends.png)

### 4. Timely Response vs. Overall Relief

All three financial products recorded timely
response rates above 97%, while overall relief
rates remained below 34%.

These findings highlight the importance of
monitoring responsiveness and complaint
outcomes as separate performance indicators.

![Timely Response vs. Overall Relief](visualizations/04_timely_response_vs_relief.png)

### 5. Monetary vs. Non-Monetary Relief

Non-monetary relief accounted for 20.78%
of all analyzed complaints, compared with
4.53% for monetary relief.

The composition of relief varied considerably
across financial product categories.

![Monetary vs. Non-Monetary Relief](visualizations/05_monetary_vs_non_monetary_relief.png)

### 6. Company-Product Relief Comparison

Substantial differences in recorded relief
rates were observed across companies,
even within the same financial product
categories.

A minimum threshold of 1,000 complaints
per company-product combination was applied
to reduce the influence of small groups.

![Company-Product Relief Heatmap](visualizations/06_company_product_relief_heatmap.png)

### 7. Complaint Forwarding Efficiency

Approximately 87.12% of complaints were
forwarded within one hour and 92.16%
within 24 hours.

The difference between the mean forwarding
time of 41.86 hours and the median of
approximately 10.8 minutes highlights
the influence of extreme values.

![Cumulative Forwarding Time](visualizations/07_cumulative_forwarding_time.png)

**Note:** The cumulative percentage at 365 days
rounds to 100.00%. One complaint exceeded
this threshold.

## Business Recommendations

Based on the analytical findings, four
strategic priorities were identified.

| Priority | Recommendation | Expected Benefit |
|---|---|---|
| 1 | Improve debt verification and dispute handling | Potential reduction in recurring complaints |
| 2 | Monitor responsiveness and relief separately | More comprehensive performance evaluation |
| 3 | Benchmark complaint outcomes across companies | Identification of improvement opportunities |
| 4 | Optimize complaint forwarding processes | Improved visibility into operational delays |

### Recommended Performance Indicators

- Complaint volume by product and issue.
- Timely response rate.
- Overall relief rate.
- Monetary and non-monetary relief rates.
- Median complaint forwarding time.
- Percentage of complaints forwarded within 24 hours.

The expected benefits represent potential
improvements rather than measured outcomes.

## Analytical Limitations

- The analysis covers three financial product
  categories during a single year.
- Complaint volumes are not adjusted for
  customer population or company market share.
- Relief rates do not directly measure
  consumer satisfaction.
- Reported complaints do not necessarily
  represent verified regulatory violations.
- Forwarding time does not represent company
  response or complaint resolution time.
- Observed patterns do not establish causality.
- Some original variables contained substantial
  amounts of missing information.

## Future Enhancements

- Multi-year complaint trend analysis.
- Population-adjusted complaint rates.
- Natural Language Processing (NLP).
- Predictive analytics for delayed responses.
- Automated reporting and monitoring.

## How to Reproduce This Analysis

### 1. Environment Setup

This project was developed using Python 3.14.7
and Visual Studio Code.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Verify dependency compatibility:

```bash
python -m pip check
```

### 2. Data Acquisition

Download the consumer complaint data from the
[CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/).

Apply the following filters:

- Date received: January 1 to December 31, 2025.
- Financial products:
  - Debt collection
  - Credit card
  - Checking or savings account

Export the data into six two-month CSV files.

Create the `data/raw/` directory and organize
the files as follows:

```text
data/
└── raw/
    ├── complaints_2025_01_02.csv
    ├── complaints_2025_03_04.csv
    ├── complaints_2025_05_06.csv
    ├── complaints_2025_07_08.csv
    ├── complaints_2025_09_10.csv
    └── complaints_2025_11_12.csv
```

Raw and processed datasets are excluded from
version control to keep the repository lightweight.

The CFPB database is updated periodically.
New downloads may produce slightly different
results from the original dataset.

### 3. Run the Analysis

1. Open the project folder in Visual Studio Code.
2. Open `cfpb_complaints_analysis.ipynb`.
3. Select the Python kernel associated with `.venv`.
4. Select **Run All** to execute the notebook.

The notebook includes data preparation, feature
engineering, exploratory data analysis,
visualizations, business recommendations,
and final data validation.

### 4. Open or Refresh the Power BI Report

1. Run the notebook to generate `data/processed/cfpb_cleaned_2025.csv`.
2. Open `dashboard/CFPB_Complaints_Dashboard_2025.pbix` in Power BI Desktop.
3. To refresh the report with a locally generated dataset, update the CSV source path in Power Query to point to your local processed file.
4. Select **Close & Apply**, refresh the report, and verify the record count.

The existing PBIX report can be explored using its imported data without refreshing the CSV source.

## Project Status

- Python data analysis: Completed.
- Data cleaning and validation: Completed.
- Exploratory data analysis: Completed.
- Data visualizations: Completed.
- Business recommendations: Completed.
- Project documentation: Completed.
- Power BI dashboard: Completed.
- Dashboard interaction testing: Completed.
- Dashboard PDF and screenshots: Completed.

## Author

**Kelys Alvarez Torres**

Data Analytics Student | Western Governors University

Focused on data analytics, business intelligence,
data quality, and data-driven decision-making.

Technical skills: Python, SQL, Excel, Power BI,
and data visualization.

[GitHub Profile](https://github.com/kelysdata)