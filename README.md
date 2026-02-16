# Portfolio Optimization using Python

This project provides a comprehensive tool for portfolio optimization using Modern Portfolio Theory (MPT). It calculates the optimal weights for a given set of assets to maximize the Sharpe Ratio, utilizing historical data and risk-free rates.

## Features

- Automated Data Retrieval: Downloads adjusted close prices for specified tickers using the `yfinance` library.
- Risk-Free Rate Integration: Fetches the latest 10-year Treasury rate from FRED (Federal Reserve Economic Data).
- Performance Metrics: Calculates lognormal returns, covariance matrix, expected annual return, and portfolio volatility.
- Optimization Engine: Uses the Sequential Least Squares Programming (SLSQP) method from `scipy.optimize` to find the weights that maximize the Sharpe Ratio.
- Visualization: Generates a bar chart showing the optimal weight distribution across assets.

## Prerequisites

Ensure you have the following Python libraries installed:

- `yfinance`
- `pandas`
- `numpy`
- `scipy`
- `fredapi`
- `matplotlib`

You can install them using pip:

```bash
pip install yfinance pandas numpy scipy fredapi matplotlib
```

## Setup and Usage

1. **API Key**: The project uses the `fredapi` to fetch treasury rates. You may need a FRED API key.
2. **Configuration**: Edit the `tickers` list in the notebook to include your desired assets.
3. **Run**: Open the `Untitled.ipynb` notebook in a Jupyter environment (like Anaconda or VS Code) and execute the cells sequentially.

## Results

The optimization process outputs:
- Optimal weight for each asset.
- Expected Annual Return of the portfolio.
- Expected Volatility (Standard Deviation).
- The maximum Sharpe Ratio achieved.

## License

This project is open-source and available for educational purposes.
