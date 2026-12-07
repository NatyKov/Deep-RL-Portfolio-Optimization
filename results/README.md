# Experimental Results

## 1. Experimental Setup

This section presents the experimental evaluation of Deep Reinforcement Learning (DRL) algorithms for financial portfolio optimization under simulated market conditions.

The experiment compares three investment strategies:

- **Optimized PPO** – Proximal Policy Optimization with Optuna hyperparameter optimization.
- **Standard A2C** – Advantage Actor-Critic.
- **Buy & Hold** – Traditional benchmark investment strategy.

### Simulation Environment

- Initial portfolio value: $100,000
- Simulation horizon: 200 steps
- Market dynamics: Markov Regime Switching
- Asset price simulation: Geometric Brownian Motion (GBM)
- Transaction cost modeling
- Custom reinforcement learning environment

---

## 2. Portfolio Backtesting

Comparison of portfolio values over time under simulated market conditions.

![Portfolio Backtesting](portfolio_backtest.png)

---

## 3. Cumulative Returns

Comparison of cumulative portfolio returns across the three investment strategies throughout the simulation period.

![Cumulative Returns](cumulative_returns.png)

---

## 4. Sharpe Ratio Comparison

The Sharpe Ratio measures risk-adjusted returns, providing insight into the relationship between investment performance and portfolio volatility.

A higher Sharpe Ratio indicates better risk-adjusted performance.

![Sharpe Ratio Comparison](sharpe_ratio.png)

---

## 5. Drawdown Analysis

Drawdown analysis evaluates the decline in portfolio value relative to its previous peak throughout the simulation period.

![Drawdown Comparison](drawdown_comparison.png)

---

## 6. Maximum Drawdown Comparison

Maximum Drawdown measures the largest peak-to-trough decline in portfolio value, providing an indication of downside risk.

![Maximum Drawdown](max_drawdown.png)

---

## 7. Total Return Comparison

Comparison of the overall percentage return achieved by each investment strategy at the end of the simulation.

![Total Return Comparison](total_return.png)

---

## 8. Performance Metrics and Experimental Data

The complete experimental results are available in the following files:

| File | Description |
|---|---|
| [Model Performance Comparison](model_comparison.csv) | Comparative performance and risk metrics |
| [Daily Trading History](daily_trading_history.csv) | Portfolio values and cumulative returns throughout the simulation |
| [Complete Research Results – Excel](RL_Trading_Project_Results.xlsx) | Comprehensive experimental data and performance metrics |

### Evaluation Metrics

- Initial Portfolio Value
- Final Portfolio Value
- Total Return
- Cumulative Returns
- Annualized Sharpe Ratio
- Maximum Drawdown

---

## 9. Research Insights

The comparative analysis focuses on:

- Evaluating the effectiveness of Deep Reinforcement Learning for portfolio optimization.
- Assessing risk-adjusted performance.
- Analyzing the trade-off between financial returns and downside risk.
- Evaluating hyperparameter optimization.
- Comparing adaptive reinforcement learning strategies against a traditional Buy & Hold benchmark.

Portfolio performance should be evaluated using multiple metrics rather than total return alone.

---

## 10. Research Limitations

The experimental results are based on synthetic financial market simulations. Further evaluation using historical market data, multiple random seeds, and different market conditions is required to assess model robustness and generalization.

The project was developed for academic and research purposes and does not constitute investment advice.
