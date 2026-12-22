# Finanzas

Python notebooks for portfolio optimization, risk analysis and backtesting, using market data from Yahoo Finance.

*Notebooks de Python para optimizar portafolios, medir riesgo y hacer backtesting.*

| Notebook | What it covers |
| --- | --- |
| [Optimizer_Portfolios_](Optimizer_Portfolios_.ipynb) | Black-Litterman, Markowitz, CAPM and the efficient frontier, compared with the S&P 500 |
| [Portafolio_Cliente_Backtesting](Portafolio_Cliente_Backtesting.ipynb) | Markowitz portfolio of six US stocks, comparing the growth of three allocations |
| [Informe Quantitativo Bufete](Informe%20Quantitativo%20Bufete.ipynb) | Risk report: drawdowns, volatility, Sharpe ratio, VaR and CVaR |
| [Evaluating strategy from a regression model](Evaluating%2Bstrategy%2Bbuilt%2Bfrom%2BRegression%2Bmodel.ipynb) | A signal-based strategy on SPY using world indices |
| [TrabajoFinalRayoMcqueen](TrabajoFinalRayoMcqueen.ipynb) | Final project: a risk-aversion questionnaire feeding a Black-Litterman portfolio, with expected returns from CAPM |

## Run it

Open a notebook in Google Colab, or run it locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Known limitations

- The risk report imports a local `risk` module that is not in this repository yet.
- The regression notebook uses the next day's SPY price as an input (`shift(-1)`), so its results are not a valid backtest.
- The notebooks were written against 2023 and 2024 versions of `yfinance`. Newer versions may return different columns.

For learning purposes only. This is not investment advice.
