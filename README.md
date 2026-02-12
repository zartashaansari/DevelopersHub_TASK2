# Stock-Price-Prediction

## Task Objective
The goal of this task is to predict the next day's closing price of a selected stock using historical stock market data. The project demonstrates time series data handling, regression modeling, and evaluation of predictive performance.

## Dataset Used
- Source: Yahoo Finance (via `yfinance` Python library)
- Stock Example: Apple Inc. (AAPL)
- Features:
  - Open
  - High
  - Low
  - Close
  - Volume
- Target:
  - Next day’s Close price (created using `.shift(-1)`)

## Models Applied
- **Linear Regression**:
  - Trained on historical features to predict the next day’s closing price.
  - Dataset split chronologically: 80% training, 20% testing.
- (Optional for future improvement: Random Forest Regressor or Gradient Boosting)

## Key Results and Findings
- Root Mean Squared Error (RMSE): ~3.75  
  - This indicates that the model’s predicted prices are, on average, within ~$3.75 of the actual closing price.
- Visualization:
  - Predicted prices closely follow actual prices, showing the model captures general trends in the stock data.
- Observations:
  - Linear Regression provides a reasonable baseline for stock price prediction.
  - Including previous day’s Close price as a feature can improve prediction accuracy.
  - Time series data requires careful splitting to prevent future data leakage.

## Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- yfinance
