# Experimental Results

## Experimental Setup

- Initial portfolio value: $100,000
- Backtesting horizon: 200 simulation steps
- Market simulation: Markov Regime Switching
- Price dynamics: Geometric Brownian Motion (GBM)
- Strategies: Optimized PPO, Standard A2C, and Buy & Hold

## Portfolio Backtesting

![Portfolio Backtest](portfolio_backtest.png)

## Cumulative Returns

![Cumulative Returns](cumulative_returns.png)

## Sharpe Ratio Comparison

![Sharpe Ratio](results/sharp_ratio.png)

## Drawdown Analysis

![Drawdown Comparison](drawdown_comparison.png)

## Maximum Drawdown Comparison

![Maximum Drawdown](max_drawdown.png)

## Total Return Comparison

![Total Return](total_return.png)

## Performance Metrics

[View the complete model comparison table](model_comparison.csv)

## Research Focus

The experimental evaluation investigates the trade-off between portfolio returns, risk-adjusted performance, and downside risk under simulated market conditions.

## Limitations

The results are based on synthetic financial market simulations and do not establish performance in real-world financial markets. Further evaluation across multiple random seeds and market scenarios is required.
