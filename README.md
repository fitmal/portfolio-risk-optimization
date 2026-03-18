## Portfolio Risk & Optimization Analysis

This project analyzes a multi-asset portfolio consisting of SPY, TLT, GLD, and QQQ using historical market data.

### Objectives

- Evaluate portfolio risk and performance
- Compare risk measures under different assumptions
- Optimize portfolio allocation
- Understand sources of portfolio risk

### Methods

- Historical return and volatility analysis
- Correlation matrix and diversification analysis
- Value at Risk (VaR):
  - Historical simulation
  - Monte Carlo (Gaussian) simulation
- Drawdown analysis
- Sharpe ratio optimization (constrained)
- Risk contribution (volatility decomposition)

### Key Findings

- The optimized portfolio is primarily composed of SPY and TLT, combining equity exposure with bonds to improve risk-adjusted returns.
- Assets such as GLD and QQQ receive negligible or zero weight, indicating limited diversification benefits in this setting.
- Historical VaR is more conservative than Monte Carlo VaR, suggesting that Gaussian assumptions underestimate tail risk.
- Risk contribution analysis shows that equity exposure dominates portfolio risk.
- Drawdown analysis highlights significant peak-to-trough losses not captured by volatility alone.

### Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- yfinance
