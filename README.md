[![Ahsan Takmeel · Quant Developer · Forex and PSX trader. The heatmap shows correlations between institutional flows and future sector returns.](./flow.svg)](https://github.com/M-Ahsan-Takmeel/psx-flow-engine/blob/be653e0c054204b7e3c9ef50f3eeae2ce60ded4e/output/ic_matrix.csv)

I’m **Ahsan Takmeel**, a quant developer trading forex and equities on the Pakistan Stock Exchange (PSX). I build research tools in Python to answer questions that come up when I trade.

One I keep coming back to: **when the rupee weakens, which PSX sectors are most exposed, and how quickly does that exposure change?**

My [**PSX Quant Regime Engine**](https://github.com/M-Ahsan-Takmeel/psx-quant-regime-engine) uses a Kalman filter to track how sensitive stocks and sectors are to USD/PKR and Brent crude. I then backtest sector rotation with execution delays, price limits, spreads and taxes.

## Research & trading tools

| Question | What I built |
| :--- | :--- |
| Do institutional flows lead sector returns? | [**PSX Flow Engine**](https://github.com/M-Ahsan-Takmeel/psx-flow-engine) compares eight investor groups across seven sectors. The banner shows its [rank correlations](https://github.com/M-Ahsan-Takmeel/psx-flow-engine/blob/be653e0c054204b7e3c9ef50f3eeae2ce60ded4e/output/ic_matrix.csv). |
| Does a trend signal survive trading costs? | [**PSX Backtester**](https://github.com/M-Ahsan-Takmeel/psx-quant-backtester) trades at the next open and compares a moving-average crossover with an RSI filter against buy-and-hold. |
| How much can I risk per trade? | [**RiskLens**](https://github.com/M-Ahsan-Takmeel/RiskLens) simulates up to 2,000 equity paths to estimate how often a position size leads to a given drawdown. |

## Research note · The cost of sitting out

I trained a random forest to predict whether a stock would close higher the next day. The strategy held cash on predicted down days. Here’s how that played out on two PSX stocks in the out-of-sample backtest.

| Stock | Strategy, net | Buy & hold | Difference |
| :--- | ---: | ---: | ---: |
| Lucky Cement `LUCK` | −11.53% | −13.34% | +1.81 pp |
| Oil & Gas Development `OGDC` | +0.78% | +13.63% | −12.85 pp |

On LUCK, the model beat the benchmark and still lost money. On OGDC, it caught just **27% of up days**. The first thing I’d check before changing the model is how much of each rally it spent in cash.

[Read the experiment](https://github.com/M-Ahsan-Takmeel/psx-ml-predictor/tree/7ef91d6ab36cb60bc823e420e9324d3bd254237a#readme) · [Inspect the equity curves](https://github.com/M-Ahsan-Takmeel/psx-ml-predictor/blob/7ef91d6ab36cb60bc823e420e9324d3bd254237a/output/prediction_report.png)

## AI & software development

I also build software outside markets. In [**Battleship AI**](https://github.com/M-Ahsan-Takmeel/battleship-ai), I put nine agents up against a moving target to see how they handle incomplete information. In [**HierVault**](https://github.com/M-Ahsan-Takmeel/hiervault), I built a vault that lets you switch access controls on and off to see which operations each policy blocks.

If you’re working with PSX data, testing trading strategies or building AI tools, I’d love to compare notes.

[LinkedIn](https://www.linkedin.com/in/muhammad-ahsan-takmeel-131539382/) · [Email](mailto:ahsantakmeel516@gmail.com) · [All repositories](https://github.com/M-Ahsan-Takmeel?tab=repositories)
