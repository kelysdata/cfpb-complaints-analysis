# Consumer Financial Complaints
## Compliance Risk & Trend Analysis

**2025 | CFPB Consumer Complaint Database | Python Data Analytics Project**

## Project Overview

This project analyzes 457,367 consumer financial complaints to identify complaint trends, potential compliance risk indicators, operational inefficiencies, and opportunities for improving consumer protection.

Using Python, statistical analysis, and data visualization, the project transforms raw complaint data into actionable business insights and strategic recommendations.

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
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
cfpb-complaints-analysis/
│
├── dashboard/
├── data/
│   ├── raw/
│   └── processed/
├── visualizations/
├── .gitignore
├── 01_data_exploration.ipynb
├── README.md
└── requirements.txt
```

Raw and processed datasets are stored locally
and excluded from version control.

The dashboard directory is reserved for
future project expansion.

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

[View the Jupyter Notebook](01_data_exploration.ipynb)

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

- Interactive Power BI dashboard.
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
2. Open `01_data_exploration.ipynb`.
3. Select the Python kernel associated with `.venv`.
4. Select **Run All** to execute the notebook.

The notebook includes data preparation, feature
engineering, exploratory data analysis,
visualizations, business recommendations,
and final data validation.

## Project Status

- Python data analysis: Completed.
- Data cleaning and validation: Completed.
- Exploratory data analysis: Completed.
- Data visualizations: Completed.
- Business recommendations: Completed.
- Project documentation: Completed.
- Power BI dashboard: Planned.

## Author

**Kelys Alvarez Torres**

Data Analytics Student | Western Governors University

Focused on data analytics, business intelligence,
data quality, and data-driven decision-making.

Technical skills: Python, SQL, Excel, Power BI,
and data visualization.

[GitHub Profile](https://github.com/kelysdata)