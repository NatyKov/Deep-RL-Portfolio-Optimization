# Portfolio Optimization Using Deep Reinforcement Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Stable Baselines3](https://img.shields.io/badge/Stable_Baselines3-168AAD?style=for-the-badge)
![Optuna](https://img.shields.io/badge/Optuna-2563EB?style=for-the-badge)
![Gymnasium](https://img.shields.io/badge/Gymnasium-16A34A?style=for-the-badge)
![Deep RL](https://img.shields.io/badge/Deep_Reinforcement_Learning-7C3AED?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

## Project Overview

A research project exploring Deep Reinforcement Learning
(DRL) for financial portfolio optimization, algorithmic
trading, and risk management.
# Portfolio Optimization Using Deep Reinforcement Learning

## Project Overview

A research project exploring Deep Reinforcement Learning (DRL) for financial portfolio optimization, algorithmic trading, and risk management.

The project includes the independent design and implementation of a custom financial simulation environment, development and optimization of reinforcement learning agents, and comparative evaluation against a traditional Buy & Hold strategy.

## Technologies

- Python
- PyTorch
- Stable-Baselines3
- Gymnasium
- Optuna
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Research Objectives

- Develop a custom financial simulation environment.
- Implement and evaluate Deep Reinforcement Learning algorithms.
- Optimize model hyperparameters using Optuna.
- Simulate dynamic financial market conditions.
- Evaluate portfolio returns and risk-adjusted performance.
- Compare reinforcement learning strategies against a traditional investment benchmark.

## Methodology

### Financial Simulation Environment

- Markov Regime Switching
- Geometric Brownian Motion (GBM)
- Bull and Bear market simulation
- Transaction cost modeling
- Portfolio management
- Custom reinforcement learning environment

### Reinforcement Learning Models

| Model | Description |
|---|---|
| Optimized PPO | Proximal Policy Optimization with hyperparameter optimization |
| Standard A2C | Advantage Actor-Critic |
| Buy & Hold | Traditional investment benchmark |

### Model Optimization

Hyperparameter optimization using Optuna to improve reinforcement learning model performance.

### Performance Evaluation

- Total Return
- Cumulative Returns
- Annualized Sharpe Ratio
- Maximum Drawdown
- Portfolio Value

---

## Experimental Results

### Portfolio Backtesting Under Markov Regime Switching

Comparison of portfolio performance under simulated Bull and Bear market regimes.

![Portfolio Backtesting](results/portfolio_backtest.png)

### Cumulative Returns

Comparison of cumulative returns throughout the simulation period.

![Cumulative Returns](results/cumulative_returns.png)

### Sharpe Ratio Comparison

Evaluation of risk-adjusted portfolio performance.

![Sharpe Ratio](results/sharpe_ratio.png)

### Maximum Drawdown Comparison

Comparison of the largest peak-to-trough portfolio decline across investment strategies.

![Maximum Drawdown](results/max_drawdown.png)

### Total Return Comparison

Comparison of overall portfolio returns.

![Total Return](results/total_return.png)

### Drawdown Analysis

Evaluation of downside risk throughout the simulation period.

![Drawdown Analysis](results/drawdown_comparison.png)

---

## Detailed Experimental Results

| Resource | Description |
|---|---|
| [Experimental Results](results/README.md) | Complete experimental analysis and visualizations |
| [Model Comparison](results/model_comparison.csv) | Comparative performance metrics |
| [Daily Trading History](results/daily_trading_history.csv) | Portfolio values and cumulative returns |
| [Complete Results – Excel](results/RL_Trading_Project_Results.xlsx) | Comprehensive experimental data |

## Research Paper

[Read the Research Paper](paper/)

## Source Code

[View Google Colab Notebooks](notebooks/)

## Repository Structure

```text
Portfolio-Optimization/
├── paper/
├── notebooks/
├── results/
├── requirements.txt
└── README.md
```

## Installation

Clone the repository and install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook in Google Colab or Jupyter Notebook and execute the cells sequentially.

## Key Research Contributions

- Independent development of a custom financial simulation environment.
- Application of Deep Reinforcement Learning to portfolio optimization.
- Integration of stochastic financial market modeling.
- Hyperparameter optimization and comparative model evaluation.
- Quantitative analysis of portfolio returns and downside risk.
- Structured experimental analysis and result visualization.

## Research Limitations

The experimental results are based on synthetic financial market simulations. Further evaluation using historical market data, multiple random seeds, and diverse market conditions is required to assess model robustness and generalization.

## Disclaimer

This project was developed for academic and research purposes and does not constitute financial or investment advice.
