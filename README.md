# Egypt Central Bank Exchange Rate Analysis & Forecasting

An end-to-end data analysis project that extracts historical USD exchange rates from the Central Bank of Egypt, performs exploratory data analysis (EDA), statistical analysis, data visualization, and predicts future exchange rates using Facebook Prophet.

---

## Project Overview

This project automates the collection of historical USD exchange rates from the Central Bank of Egypt website using Selenium, then performs a complete data analysis pipeline including:

- Automated data extraction
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Correlation analysis
- Linear Regression (OLS)
- Time Series Analysis
- Exchange rate forecasting using Prophet

---

## Features

- Scrape exchange rate data directly from the Central Bank of Egypt.
- Clean and preprocess historical exchange rate data.
- Analyze Buy and Sell prices.
- Calculate descriptive statistics.
- Detect highest and lowest exchange rates.
- Correlation analysis between Buy and Sell prices.
- Linear Regression using Statsmodels.
- Visualize yearly and daily exchange rate trends.
- Forecast future exchange rates using Prophet.

---

## Technologies Used

- Python
- Selenium
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Prophet
- Jupyter Notebook

---

## Project Structure

```
Egypt-Central-Bank-Exchange-Rate-Analysis
│
├── notebook/
│   └── Analysis_Central_Bank_Dollar.ipynb
│
├── screenshots/
│   ├── yearly_trend.png
│   ├── daily_trend.png
│   ├── correlation.png
│   ├── regression.png
│   └── forecast.png
│
├── README.md
└── requirements.txt
```

---

## Analysis Workflow

1. Scrape historical exchange rate data.
2. Import Excel data into Pandas.
3. Clean and prepare the dataset.
4. Perform descriptive statistics.
5. Detect minimum and maximum prices.
6. Analyze yearly exchange rate trends.
7. Perform correlation analysis.
8. Fit an Ordinary Least Squares (OLS) regression model.
9. Forecast future exchange rates using Prophet.

---

# Results


![Yearly Trend](screenshots/yearly_trend.png)

---


![Daily Trend](screenshots/daily_trend.png)

---


![Regression](screenshots/forecast2.png)

---


![Forecast](screenshots/forecast.png)

---

## Key Insights

- Historical USD exchange rates were successfully collected automatically.
- Buy and Sell prices show an extremely strong positive correlation.
- Exchange rates experienced significant growth during the analyzed period.
- Prophet generated future exchange rate forecasts with confidence intervals.
- Statistical analysis supports the observed market trend.

---

## Future Improvements

- Add support for multiple currencies.
- Build an interactive Streamlit dashboard.
- Automate daily data collection.
- Deploy the forecasting model as a web application.
- Integrate real-time exchange rate APIs.

---

## Author

**Karim Maher**

Data Science • Machine Learning • Marketing Analytics • Flutter

GitHub:
https://github.com/karimhenish