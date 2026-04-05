# Energy Sector Portfolio Analysis & Return Prediction

## Overview
A quantitative analysis of a nine-security portfolio spanning the energy and financial sectors, covering January 2020 through December 2024. The project examines risk, return, and correlation characteristics, applies Modern Portfolio Theory to identify optimal portfolio weights, simulates forward-looking return scenarios using Monte Carlo methods, quantifies downside exposure through Value at Risk, and tests the predictability of return direction using a Random Forest classifier.

## Stocks Analyzed
- XOM: ExxonMobil (Oil Major)
- CVX: Chevron (Oil Major)
- COP: ConocoPhillips (E&P)
- SLB: Schlumberger (Oilfield Services)
- NEE: NextEra Energy (Renewables)
- JPM: JPMorgan Chase (Finance)
- GS: Goldman Sachs (Finance)
- XLE: Energy Sector ETF (Sector Benchmark)
- SPY: S&P 500 ETF (Market Benchmark)

## Tools Used
Python, pandas, numpy, yfinance, matplotlib, seaborn, plotly, scikit-learn, scipy

## Project Sections
1. Data Collection and Cleaning
2. Performance Analysis
3. Risk Analysis
4. Correlation Analysis
5. Portfolio Optimization
6. Monte Carlo Simulation
7. Value at Risk
8. Machine Learning Return Prediction

## Key Findings
- Goldman Sachs delivered the strongest risk-adjusted return with a Sharpe ratio of 0.72
- ConocoPhillips generated the highest absolute return among energy names at 21.82% annualized
- NextEra Energy provided the most meaningful portfolio diversification due to its low correlation with traditional energy names
- Schlumberger carried the highest volatility at 49% annualized and the deepest maximum drawdown at 70%
- The optimized portfolio concentrated in Goldman Sachs and ExxonMobil, achieving a Sharpe ratio of 0.67
- Monte Carlo simulation produced a 42.6% probability of profit over a one-year horizon on the optimal portfolio
- Value at Risk at the 99% confidence level was 4,316 on a 100,000 investment
- Random Forest classification achieved 48.79% accuracy, consistent with efficient market theory

## Limitations
- All analysis is based on historical data and past performance is not indicative of future results
- The portfolio optimization relies on historical return distributions which may not reflect future market conditions
- The Monte Carlo simulation assumes returns follow a normal distribution, which understates the frequency of extreme market events
- The machine learning model uses only technical price features and does not incorporate fundamental data, macroeconomic variables, or market sentiment
- The five-year window includes an unusually disruptive period beginning with the COVID-19 market crash, which may distort long-run return and risk estimates
- Value at Risk estimates assume stable correlations between assets, which historically break down during periods of market stress

## Data Sources
All historical price data was sourced from Yahoo Finance via the yfinance Python library. Data covers the period January 1, 2020 through December 31, 2024 and reflects adjusted closing prices to account for dividends and stock splits.

## How to Run
1. Clone the repository
2. Install dependencies: pip install pandas numpy yfinance matplotlib seaborn plotly scikit-learn scipy
3. Open the notebooks folder and run energy_portfolio_analysis.ipynb
4. All chart outputs are saved to the outputs folder