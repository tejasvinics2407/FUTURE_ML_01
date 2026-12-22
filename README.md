# Sales & Demand Forecasting for Businesses

## Project Overview
This project focuses on analyzing historical sales data and building Machine Learning models to forecast future sales. The goal is to help businesses understand sales trends and make better inventory and business planning decisions.

## Dataset
- Dataset: Sample Superstore
- Total records: 9,994
- Time period: 2014–2017
- Target variable: Sales

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and understanding
2. Data cleaning and preprocessing
3. Date conversion and feature engineering
4. Monthly sales aggregation
5. Exploratory Data Analysis
6. Training and testing data split
7. Random Forest Regression
8. Linear Regression
9. Model evaluation using MAE, RMSE and R²
10. Future sales forecasting
11. Business insights and recommendations

## Models and Evaluation

Two regression models were evaluated:

| Metric | Random Forest | Linear Regression |
|---|---:|---:|
| MAE | 13,941.49 | 11,599.75 |
| RMSE | 16,581.37 | 17,017.19 |
| R² | 0.516 | 0.490 |

Linear Regression achieved lower MAE, while Random Forest achieved lower RMSE and a slightly higher R².

## Future Sales Forecasting
The Linear Regression model was used to forecast monthly sales for January to June 2018.

## Business Applications
- Inventory planning
- Sales trend analysis
- Budget planning
- Demand estimation
- Business decision-making

## Limitations
The dataset contains only 48 monthly observations after aggregation. The models have moderate predictive performance, and future forecasts should be treated as estimates rather than guaranteed sales.

## How to Run
1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open `notebooks/sales_forecasting.ipynb` in Jupyter Notebook.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates an end-to-end sales forecasting workflow using Python and Machine Learning, from data preprocessing to future sales prediction and business interpretation.