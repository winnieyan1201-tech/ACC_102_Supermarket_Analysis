# Supermarket Sales Analysis Project

## Project Overview
This repository contains a Python-based business analysis project built for **ACC102 Track 2 – GitHub Data Analysis Project**. The project analyses supermarket transaction data and turns it into practical insight for supermarket store managers.

## Analytical Problem
The project addresses the following business questions:

- Which branch performs best, and is that driven by traffic volume or basket size?
- Which product lines contribute most to revenue and gross income?
- At what time of day are sales strongest?
- Are members more valuable because they spend more per visit or because they visit more often?
- Is customer spending related to customer satisfaction?
- Do different branches depend on different product categories?

## Intended User
The intended user is a **supermarket store manager** who needs evidence-based support for decisions about inventory, staffing, promotions, branch strategy, and customer management.

## Dataset
- **File:** `supermarket_sales_sample.csv`
- **Type:** supermarket transaction dataset
- **Source context:** CSV file provided for course-based educational analysis in **ACC102**
- **Access date:** 12 April 2026

## Project Files
- `supermarket_sales_analysis.ipynb` – main notebook
- `supermarket_sales_sample.csv` – dataset used by the notebook
- `README.md` – repository overview and instructions
- `requirements.txt` – core Python dependencies

## Python Methods Used
This project includes:

- data loading with pandas
- initial data inspection
- data cleaning and type conversion
- feature creation from date and time variables
- grouped summaries and KPI comparison
- data visualisation with matplotlib
- correlation analysis
- gross income analysis for stronger business interpretation
- business recommendations and reproducibility notes

## Key Findings
1. **Branch performance is uneven, and revenue alone is not enough.** Branch A leads in total revenue and gross income, while Branch C handles the most transactions.
2. **A small number of categories drive both revenue and gross income.** Fashion accessories and electronic accessories are the strongest commercial contributors.
3. **Sales peak in the late afternoon.** The strongest operating hours are 14:00 and 17:00.
4. **Members are more valuable overall, but not per transaction.** Their total revenue is higher mainly because they appear more often, while normal customers have the higher average basket value.
5. **Spending and customer rating are not strongly related.** Higher sales do not automatically imply better customer experience.
6. **Branches differ in category strength.** This supports branch-specific rather than one-size-fits-all decisions.

## Business Value
The notebook helps store managers understand:

- where revenue and gross income come from
- when demand is strongest
- how branches differ in both traffic and basket value
- which customer group drives value and why
- why category and branch decisions should use multiple KPIs

## How to Run
1. Make sure `supermarket_sales_sample.csv` is in the same folder as the notebook.
2. Open `supermarket_sales_analysis.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells from top to bottom.

## Required Libraries
- pandas
- numpy
- matplotlib

## Limitations
- The dataset is relatively small.
- The analysis is descriptive rather than predictive.
- Gross income is available, but gross margin percentage is constant across the dataset, so deep profitability comparison is limited.
- Important variables such as promotion activity, seasonality, and repeat purchase behaviour are not included.

## Future Development
Possible next steps include:

- building a branch-level KPI dashboard
- adding true margin differences and promotion data
- testing simple forecasting or customer segmentation methods
- validating the results on a larger or more recent dataset
