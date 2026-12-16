# Retail-Sales-Analytics-Forecasting
End-to-end retail sales analysis using Python, statistical sampling, hypothesis testing, multiple linear regression, and ARIMA/SARIMA forecasting.

# Retail Sales Analytics and Forecasting

## Project Overview

This project presents an end-to-end statistical analysis of retail sales data to identify business performance patterns, investigate factors associated with sales revenue, and forecast future sales.

The analysis was conducted using 20,000 retail transactions and 365 daily sales observations across five regions in Ireland: Dublin, Cork, Galway, Limerick and Waterford.

## Project Objectives

- Compare simple random sampling and stratified random sampling techniques.
- Evaluate sales performance across regions, product categories and sales channels.
- Investigate the relationship between advertising expenditure and sales revenue.
- Develop and evaluate simple and multiple linear regression models.
- Evaluate regression assumptions through statistical diagnostic tests.
- Develop and compare ARIMA and SARIMA models for daily sales forecasting.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Dataset Overview

| Dataset | Observations | Variables |
|---|---:|---:|
| Retail Transactions | 20,000 | 16 |
| Daily Retail Sales | 365 | 7 |

The datasets contain information on sales revenue, profit, advertising expenditure, customer demographics, product categories, discounts, units sold and sales channels.

## Methodology

### 1. Data Cleaning and Preparation

- Missing value detection
- Duplicate record detection
- Data type validation
- Date conversion
- Descriptive statistical analysis

### 2. Sampling and Hypothesis Testing

Two sampling techniques were implemented using a sample size of 1,000 observations each:

- Simple Random Sampling
- Stratified Random Sampling

One-sample t-tests were conducted at a 5% significance level to compare sample revenue means with the population mean.

| Metric | Population | Simple Random | Stratified |
|---|---:|---:|---:|
| Sample Size | 20,000 | 1,000 | 1,000 |
| Mean Revenue (€) | 181.62 | 181.61 | 184.49 |
| Standard Deviation | 179.55 | 176.79 | 175.88 |
| P-value | - | 0.9989 | 0.6063 |

Simple random sampling produced a mean closer to the population mean, while stratified sampling better preserved regional representation.

![Sampling Comparison](figures/regional_sampling_comparison.png)

### 3. Exploratory Data Analysis

The exploratory data analysis investigated:

- Sales revenue by region
- Sales revenue by product category
- Sales performance by sales channel
- Units sold by product category
- Correlations between numerical variables
- Sales and profit trends over time

#### Key Business Insights

- Total sales revenue amounted to €3.63 million.
- Dublin generated the highest regional revenue, accounting for approximately 41.3% of total sales.
- Electronics was the highest-performing product category by revenue, generating €1.35 million.
- Grocery recorded the highest number of units sold.
- In-store transactions accounted for approximately 70.5% of total revenue.

 ![Sales by Category](figures/sales_by_category.png)

![Sales by Channel](figures/sales_by_channel.png)

### 4. Regression Modelling

Simple and multiple linear regression models were developed to investigate factors associated with sales revenue.

The dataset was divided into 80% training data and 20% testing data.

Four regression models were developed using progressively expanded sets of independent variables.

#### Model Evaluation

| Model | MAE | MSE | R² |
|---|---:|---:|---:|
| Simple Linear Regression | 117.77 | 30,651.29 | 0.02 |
| Multiple Linear Regression 1 | 88.02 | 18,013.74 | 0.43 |
| Multiple Linear Regression 2 | 87.60 | 17,863.73 | 0.43 |
| Multiple Linear Regression 3 | 65.70 | 11,306.49 | 0.64 |

Multiple Linear Regression 3 achieved the best predictive performance, explaining approximately 64% of the variation in sales revenue on the test dataset.

The final model also achieved a 44.2% reduction in Mean Absolute Error compared with the simple linear regression model.

#### Regression Diagnostics

The final regression model was evaluated using:

- Linearity assessment
- Variance Inflation Factor (VIF)
- Residual analysis
- Shapiro-Wilk test
- Q-Q plot
- Durbin-Watson test

The diagnostic analysis identified evidence of heteroscedasticity and non-normal residuals, highlighting opportunities for further model improvement.

![Correlation Heatmap](figures/correlation_regression_3.png)

![Regression Comparison](figures/regression_model_comparison.png)

### 5. Time Series Analysis and Forecasting

Daily sales data was analysed to investigate temporal patterns and develop forecasting models.

The analysis involved:

- Time series decomposition
- Augmented Dickey-Fuller test
- Autocorrelation Function (ACF)
- Partial Autocorrelation Function (PACF)
- ARIMA modelling
- SARIMA modelling
- Ljung-Box residual diagnostic tests

A chronological 80:20 train-test split was used to preserve the temporal ordering of the data.

#### Forecasting Model Evaluation

| Model | MAE | MSE | MAPE |
|---|---:|---:|---:|
| ARIMA(0,0,0) | 2,586.45 | 10,067,310.88 | 20.9% |
| ARIMA(1,0,1) | 2,586.15 | 10,068,028.20 | 20.9% |
| SARIMA(0,0,0)(1,0,0,7) | 2,564.50 | 9,883,598.96 | 20.8% |

The SARIMA model achieved the lowest forecasting error across the three evaluation metrics, although residual autocorrelation indicated that further model refinement was necessary.

![Seasonal Decomposition](figures/seasonal_decomposition.png)

![Forecasting Model Comparison](figures/forecast_model_comparison.png)

## Key Findings

- Stratified sampling provided better regional representation.
- Dublin and Electronics were the leading revenue contributors in their respective categories.
- Advertising expenditure alone demonstrated limited predictive capability.
- Introducing additional explanatory variables substantially improved regression performance.
- SARIMA achieved the best observed forecasting performance among the models evaluated.

## Limitations and Future Improvements

- Investigate alternative regression models and interaction effects.
- Address heteroscedasticity in the regression residuals.
- Evaluate explanatory variables based on their availability at prediction time.
- Compare forecasting models using rolling time series validation.
- Investigate additional seasonal patterns and forecasting techniques.

## Installation

Install the required Python libraries:

    pip install -r requirements.txt

Place the required datasets in the data directory and run the Jupyter Notebook.

## Author

**Dotun Farombi**



