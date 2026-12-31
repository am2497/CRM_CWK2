
# Predictive Modelling and Change Management in Financial Technology

## CRM & CM with Business Intelligence – Individual Coursework 2

### Project Overview

This repository contains the Python implementation, datasets and predictive modelling analysis developed for the CRM & CM with Business Intelligence module at the University of Westminster.

The project investigates the application of predictive modelling to financial data and evaluates the organisational implications of adopting intelligent finance within financial technology organisations.

## Assessment Information

| Item | Details |
|---|---|
| University | University of Westminster |
| Module | CRM & CM with Business Intelligence |
| Module Code | 6BUIS017W |
| Assessment | Individual Coursework 2 |
| Academic Year | 2026/27 |

## Task A – Predicting Microsoft Stock Prices (75 Marks)

Task A investigates the application of machine learning and statistical modelling to forecast Microsoft (MSFT) stock prices using five years of historical financial data.

The objective is to predict the next trading day's adjusted closing price using historical technical indicators.

### Assessment Components

- **A1 – Data Visualisation:** Exploration of historical stock price trends and volatility.
- **A2 – Explanatory Variables:** Calculation and interpretation of technical indicators.
- **A3 – Data Preparation:** Chronological training and testing split.
- **A4 – Linear Regression:** Model definition and training.
- **A5 – Prediction and Evaluation:** Performance evaluation and visualisation.
- **A6 – Regression Equation:** Interpretation of regression coefficients and intercept.
- **A7 – Random Forest:** Model implementation, evaluation and comparative analysis.

### Data Source

Historical Microsoft stock market data was obtained from Yahoo Finance using the `yfinance` Python library.

- Stock ticker: MSFT
- Frequency: Daily trading observations
- Historical period: Five years
- Target variable: Next trading day's adjusted closing price
- Training and testing split: Approximately 70:30 (chronological)

### Feature Engineering

The following technical indicators were calculated:

| Indicator | Description |
|---|---|
| MA20 | 20-day Simple Moving Average |
| EMA20 | 20-day Exponential Moving Average |
| MA50 | 50-day Simple Moving Average |
| RSI | 14-day Relative Strength Index |

### Predictive Models

Two predictive models were implemented and evaluated:

#### Linear Regression

Explanatory variables:

- MA20
- MA50

#### Random Forest Regressor

Explanatory variables:

- MA20
- EMA20
- MA50
- RSI

The Random Forest model was implemented using PyCaret within a separate Python environment.

### Model Evaluation

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)
- Actual versus predicted price visualisations

The analysis also considers predictive uncertainty, model limitations, generalisability and operational readiness.

## Task B – Change Management in Financial Technology (25 Marks)

Task B investigates the following research question:

> How can financial technology organisations implement data-driven change management strategies when adopting predictive modelling and intelligent finance?

The research focuses on transitioning towards AI-assisted, risk-based fraud investigation within financial technology organisations.

The discussion covers:

- B1 – Business Purpose
- B2 – Predictive Modelling
- B3 – People and Processes
- B4 – Governance and Risk
- B5 – Implementation and Evaluation
- B6 – Conclusion

Kotter's eight-step change management framework is applied to evaluate organisational readiness, stakeholder engagement, employee resistance and sustainable adoption.

The research also evaluates responsible AI governance, customer protection, human oversight and phased implementation strategies.

## Technologies and Libraries

- Python
- Google Colaboratory
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Yahoo Finance (yfinance)
- PyCaret

## Reproducibility

The project uses chronological data partitioning to preserve the temporal structure of financial data and reduce the risk of data leakage.

Random seed: `42`

PyCaret version: `3.3.2`

Python version for the PyCaret environment: `3.11.18`

### Running the Project

1. Clone or download this repository.
2. Open the relevant Jupyter notebooks in Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. Ensure the relevant datasets are accessible.
5. Execute the notebook cells sequentially.
6. Review the generated predictions, visualisations and evaluation metrics.

The PyCaret notebook should be executed within its compatible Python environment.

## Limitations

Historical stock price performance does not guarantee future predictive accuracy. Financial markets are influenced by changing economic conditions, external events and market behaviour.

The models are developed for academic and analytical purposes and should not be interpreted as financial investment recommendations.

## Academic Purpose

This repository has been developed for academic assessment and demonstrates the application of predictive modelling, business intelligence and organisational change management within financial technology.
