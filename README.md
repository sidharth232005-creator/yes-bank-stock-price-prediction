# Yes Bank Stock Closing Price Prediction

Estimates Yes Bank's monthly closing price from the same month's Open, High and Low prices, using data from July 2005 to November 2020.

## Files
- `Yes Bank ML Submission.ipynb`: full analysis, charts, hypothesis tests and models
- `data_YesBank_StockPrices.csv`: monthly stock prices
- `requirements.txt`: Python libraries

## How to run
In Google Colab, upload the notebook and the CSV, then choose **Runtime > Run all**.

On your own computer:

    pip install -r requirements.txt
    jupyter notebook "Yes Bank ML Submission.ipynb"

## Results (last 37 months, not used in training)
| Model | MAE (Rs) | R2 |
|---|---|---|
| Baseline (Close = Open) | 23.46 | 0.909 |
| Linear Regression (selected) | 9.56 | 0.985 |
| Ridge (tuned) | 9.57 | 0.985 |
| Random Forest (tuned) | 12.89 | 0.977 |

## Limitation
High and Low are known only at month end, so this is not a forecast of future prices.
