# Random-Forest
Return Prediction using Random Forest

This repository contains a simple Python implementation of return prediction using a Random Forest model.
The script uses historical stock price data to construct basic lag and rolling features and evaluates the predictions using standard error metrics and a simple rule-based strategy.
The code is intended as a small demonstration related to my research on return prediction and portfolio decision-making.

## Method
- Data: daily closing prices of 10 US stocks from Stooq, March 2018 to September 2022.
- Features: returns lagged by 1 and 5 days, and the mean and standard deviation of the
  previous 10 daily returns. All features use only past data, so the return being predicted
  is never part of its own input.
- Split: the first 80% of days for training, the last 20% for testing, without shuffling.

Daily returns are very hard to predict, so an R² close to or below zero is expected.

## How to run
```bash
pip install numpy pandas matplotlib scikit-learn
python random_forest_return_prediction.py
```

The script downloads the price data, so it needs an internet connection.
