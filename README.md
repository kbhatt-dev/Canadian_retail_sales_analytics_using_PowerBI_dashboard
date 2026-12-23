# Canadian Retail Sales Analytics

**Interactive Power BI dashboard | Regional sales analysis | Machine learning**

An end-to-end data mining and analytics project exploring how Canadian retail sales changed between **January 2017 and August 2026**. The project combines Statistics Canada data, interactive Power BI visualizations, DAX calculations and a Python-based linear regression model to examine regional trends, seasonality and national retail sales prediction.

> Academic group project — INFO-6150: Data Mining & Analysis, Artificial Intelligence and Machine Learning (AIM2), Fanshawe College | Fall 2026

## Project highlights

| Metric | Value |
| --- | --- |
| Monthly observations | 1,624 |
| Geographic coverage | Canada, 10 provinces and 3 territories |
| Historical coverage | 116 months |
| Regression test period | September 2025 – August 2026 |
| Linear regression MAE | CAD 1.26 billion per month |
| Seasonal baseline MAE | CAD 2.54 billion per month |
| Reduction in prediction error | Approximately 50% |

## Objectives

- Analyze long-term retail sales trends across Canada and its provinces and territories.
- Identify recurring seasonal patterns and changes in year-over-year growth.
- Build an interactive Power BI report to support regional comparisons.
- Evaluate whether linear regression improves national monthly sales predictions over a seasonal baseline.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Power BI Desktop | Interactive dashboards, filters and report development |
| Power Query | Data ingestion, transformation and validation |
| DAX | Sales measures, time-based calculations and model evaluation |
| Python | API ingestion and regression modelling |
| pandas | Data preparation and time-series feature engineering |
| scikit-learn | Linear regression and model evaluation |
| Statistics Canada Web Data Service (WDS) | Official retail sales data |

## Dataset

The project uses Statistics Canada's [Monthly retail trade sales by province and territory (Table 20-10-0056-01)](https://doi.org/10.25318/2010005601-eng).

- **Industry:** Retail trade (NAICS 44–45)
- **Sales type:** Total retail sales
- **Adjustment:** Unadjusted
- **Period:** January 2017 – August 2026
- **Frequency:** Monthly
- **Source unit:** Thousands of Canadian dollars; report visuals use billions of CAD.
- **Geographies:** National Canada total plus 13 provinces and territories.

The Canada total is already an aggregate and must not be added to the provincial and territorial values.

## Analytics workflow

```mermaid
flowchart LR
    A[Statistics Canada WDS API] --> B[Python and pandas]
    B --> C[Power Query and data validation]
    C --> D[Power BI data model and DAX]
    D --> E[Interactive regional dashboards]
    C --> F[National sales and 12-month lag]
    F --> G[Linear regression]
    G --> H[Holdout evaluation and prediction visuals]
```

### Data preparation

The group connected Power BI to Statistics Canada's WDS REST API through a Python script in Power Query. The imported data was validated for category consistency, duplicates and missing sales values.

- Confirmed the required industry, sales type, adjustment and currency units.
- Found no duplicate monthly geography records or missing sales values.
- Retained the source data-quality status codes.
- Prepared a separate national series for machine learning, leaving the regional data available for dashboard analysis.
- Developed DAX measures for currency conversion, selected-geography sales, monthly averages, year-over-year growth and prediction error.

## Power BI report

| Report area | Analysis |
| --- | --- |
| Objective | National monthly retail sales trend, 2017–2026 |
| Data Storytelling | Geography selector, calendar-month averages, quarterly sales share, monthly totals and YoY growth |
| Data Showcasing | Actual sales vs. linear regression predictions vs. seasonal baseline, with MAE comparison |
| Data Art | Regional map of August 2026 year-over-year sales growth |
| Documentation | Dataset references, project report and technical walkthrough |

The regional dashboard allows users to explore national or provincial/territorial trends. Selecting a geography changes the linked visuals, while selecting a quarterly share can further filter related charts.

## Machine learning: national retail sales prediction

We used **Linear Regression** to estimate national monthly retail sales from the previous year's sales in the corresponding calendar month.

### Model design

- **Target:** National monthly retail sales (CAD billions).
- **Predictor:** National retail sales from 12 months earlier.
- **Feature engineering:** A chronological 12-month lag created using pandas.
- **Training:** January 2018 – August 2025 (92 observations).
- **Testing:** September 2025 – August 2026 (12 held-out observations).
- **Baseline:** Repeat the actual sales value from the same month one year earlier.
- **Evaluation:** Mean Absolute Error (MAE).

The split preserves chronological order rather than randomly mixing historical and future observations. The first 12 months provide lag values and cannot themselves be used as training rows.

### Results

| Method | Held-out MAE (CAD billions/month) |
| --- | ---: |
| Same-month-last-year baseline | 2.54 |
| Linear Regression | **1.26** |

The regression model reduced the average absolute prediction error by approximately **50%** relative to the seasonal baseline on the 12-month holdout. It captured year-over-year shifts more effectively than simply repeating the previous year's sales.

This is a historical holdout evaluation, not evidence of production forecasting accuracy or a guarantee of future performance.

## Key findings

- National monthly retail sales increased from roughly CAD 40–41 billion in early 2017 to around CAD 80 billion in mid-2026.
- Sales exhibited recurring winter declines followed by increases through spring and summer.
- The dashboards captured the sharp disruption in spring 2020 and the subsequent rebound.
- Regional performance varied across provinces and territories, particularly in year-over-year growth.
- The regression model outperformed the simple seasonal baseline on the selected holdout period.

## My contribution — Krishna Bhatt

This was a collaborative academic project. My responsibility was the **Power BI dashboard and machine learning implementation**.

- Designed the national and regional Power BI visualizations, interactive filters and report storytelling.
- Implemented DAX measures for sales, seasonality, growth and model evaluation.
- Prepared the national dataset for the regression model, including the 12-month lag feature and chronological data split.
- Built the linear regression model using Python and scikit-learn and compared its performance with a seasonal baseline.
- Developed the prediction comparison chart, model error cards and technical Power BI walkthrough.

The other team members contributed to API data collection and preparation, visual analysis and the written group report.

## How to explore the project locally

1. Download or clone this repository:

   ```bash
   git clone https://github.com/kbhatt-dev/Canadian_retail_sales_analytics_using_PowerBI_dashboard.git
   ```

2. Open the project’s `.pbix` file in Power BI Desktop on Windows.
3. Use the report pages and geography selector to explore the saved dashboard.
4. For Python-based data refresh or model execution, configure a local Python installation in Power BI Desktop (**File → Options and settings → Options → Python scripting**) and install the Python dependencies used by the embedded scripts:

   ```bash
   python -m pip install pandas requests scikit-learn
   ```

5. Open **Transform data** to inspect the Power Query steps, embedded Python scripts and national modelling query. Internet access is required when refreshing data from Statistics Canada.

The original project uses a fixed historical analysis period; refreshing the API may return revised or newer source data. Keep the stated date range when reproducing the documented results.

If you do not have Power BI Desktop, refer to the exported report PDF and technical walkthrough for a static view of the analysis. Interactive filters and map tooltips are available in the PBIX rather than the static export.

## Limitations and future improvements

- Sales are unadjusted, so seasonal effects are present in the data.
- The final year is incomplete; calendar-month averages and quarterly totals therefore use unequal numbers of observations.
- The model uses only a single lagged sales feature. It does not explicitly account for inflation, economic conditions or unexpected market disruptions.
- The reported MAE is based on one 12-month test period. Rolling-window validation and comparison with additional time-series models would provide stronger evidence of generalization.
- Future work could incorporate additional features, inflation-adjusted sales and more advanced forecasting models.

## Credits

**Group 1 — INFO-6150, Fanshawe College**

- Krishna Bhatt — Power BI visualization, DAX and linear regression modelling
- Nisarg Nileshbhai Thanki — API data collection and preparation
- Gopikasri Baswarajula — visual analysis and project report

**Data source:** Statistics Canada, Table 20-10-0056-01, *Monthly retail trade sales by province and territory*. [Dataset and citation](https://doi.org/10.25318/2010005601-eng).

## Connect

**Krishna Bhatt** — AI/ML, Data Analytics & Business Intelligence

[GitHub](https://github.com/kbhatt-dev) · [LinkedIn](https://linkedin.com/in/kbhatt-dev/)
