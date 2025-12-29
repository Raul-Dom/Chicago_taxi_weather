# Chicago Taxi — EDA & Hypothesis Testing (Weather)

This project combines exploratory data analysis and hypothesis testing to analyze taxi activity in Chicago and evaluate whether average trip duration from the Loop to O'Hare International Airport changes on rainy Saturdays.

## Data (provided by TripleTen / bootcamp environment)
- `project_sql_result_01.csv`: taxi company trip counts (Nov 15–16, 2017)
- `project_sql_result_04.csv`: average trips by drop-off neighborhood (Nov 2017)
- `project_sql_result_07.csv`: Loop → O'Hare trips with weather and trip duration

> Note: The original datasets are provided in the bootcamp environment (e.g., `/datasets/...`) and are not included in this repository.

## What this project demonstrates
- Data loading & type validation
- Grouping and aggregation
- Ranking (top companies / top neighborhoods)
- Clear visualization + written conclusions
- Hypothesis formulation (H0/H1), choice of alpha, and statistical testing (two-sample t-test / Welch)

## How to run
Open the notebook in `notebooks/` and run all cells in your Python environment.

## Tech
Python • pandas • matplotlib • scipy
