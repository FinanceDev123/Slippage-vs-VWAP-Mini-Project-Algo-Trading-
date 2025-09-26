# Slippage-vs-VWAP-Mini-Project-Algo-Trading-

Slippage vs VWAP Analysis (Mini Project)
📌 Overview

This is a mini Python project that simulates trade executions and compares them against the VWAP (Volume Weighted Average Price) benchmark.
The goal is to measure slippage (execution price – VWAP) and visualize how an execution algo might perform relative to a market benchmark.

This project is a toy model — data is synthetic, but the workflow reflects real-world monitoring of algorithmic trading performance.

⚙️ Features

Generate synthetic market prices using a random walk.

Simulate executions with small slippage relative to the market.

Compute VWAP across the day.

Calculate slippage per trade.

Visualize results:

Market Price vs Execution Price vs VWAP (time series).

Distribution of Slippage (histogram).

📊 Example Output

1. Market vs Execution vs VWAP
Shows how executions (orange) track market prices (blue), compared to the smoother VWAP benchmark (green).

2. Slippage Distribution
Histogram of execution slippage relative to VWAP — illustrates how often trades beat or miss the benchmark.

🛠️ Technologies Used

Python 3

pandas – data handling

numpy – random number generation & calculations

matplotlib – visualization

📖 License

MIT License – feel free to use and adapt.
