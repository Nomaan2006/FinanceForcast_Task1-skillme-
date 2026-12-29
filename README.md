# FinanceForecaster: Algorithmic Market & Crypto Trend Engine

A Python-based stock market analysis project developed as part of my Data Science Internship at SkillMe.

The project uses historical stock market data to explore price trends, calculate volatility, engineer technical indicators and identify potential bullish and bearish market signals.

## Project Progress

### Week 1 – Pull Stock Data and Explore Trends
- Downloaded two years of historical stock data using Yahoo Finance (`yfinance`).
- Analysed Apple (AAPL), Microsoft (MSFT) and Tesla (TSLA).
- Calculated daily percentage returns.
- Visualised closing prices and moving averages.
- Compared daily volatility across all three stocks.

### Week 2 – Data Cleaning and Feature Engineering
- Checked missing values and duplicate trading dates.
- Cleaned historical stock price data.
- Created an `add_features(df)` function.
- Engineered the following features:
  - `return_1d`: Daily percentage return.
  - `ma_20`: 20-day moving average.
  - `ma_50`: 50-day moving average.
  - `lag_1`: Previous trading day's closing price.
- Implemented moving-average crossover signals:
  - `1`: Bullish crossover.
  - `-1`: Bearish crossover.
  - `0`: No crossover.
- Counted bullish and bearish signals for each stock.
- Visualised crossover signals using Matplotlib.
- Exported engineered stock data into individual CSV files.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- yfinance
- Google Colab
- Jupyter Notebook

## Project Structure

```text
FinanceForecaster/
│
├── FinanceForecaster_Task1.ipynb
│
├── data/
│   ├── AAPL_features.csv
│   ├── MSFT_features.csv
│   └── TSLA_features.csv
│
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install yfinance pandas numpy matplotlib
```

3. Open the Jupyter Notebook or upload it to Google Colab.

4. Run all cells sequentially to download stock data, perform analysis and generate engineered features.

## Disclaimer

This project is developed strictly for educational and analytical purposes. It does not constitute financial or investment advice. Historical stock performance and technical indicators do not guarantee future market results.

## Internship

**Program:** SkillMe Data Science Internship

**Project:** FinanceForecaster: Algorithmic Market & Crypto Trend Engine

**Developer:** Mohd. Nomaan Khan
