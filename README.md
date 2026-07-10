# 🎲 The Equilibrium Gambit

> *A project-driven journey through quantitative finance, probability, and strategic decision-making — from first-principles math to an autonomous trading agent.*

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=plotly&logoColor=white)](https://matplotlib.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📖 Overview

**The Equilibrium Gambit** is a structured, project-based exploration of **quantitative finance, probability theory, and strategic decision-making under uncertainty**. Every module builds toward a single goal: designing intelligent agents that can act rationally, adaptively, and profitably in adversarial, uncertain environments.

Across the journey, we:

- Study **Probability Theory**, **Financial Mathematics**, and **Stochastic Processes** from first principles.
- Build simulations using **Monte Carlo methods** and **Markov Chains** to model uncertainty and market dynamics.
- Explore casino mathematics through the **Law of Large Numbers**, **Gambler's Ruin**, the **Kelly Criterion**, **House Edge**, and betting strategies.
- Learn **Bayesian Inference**, **Game Theory**, **Mixed-Strategy Nash Equilibria**, signaling, bluffing, and sequential decision-making through interactive simulations.
- Implement everything in **Python**, using **NumPy**, **Pandas**, **Matplotlib**, and **SciPy** for simulation, visualization, and analysis.
- Develop intuition for **algorithmic trading**, **market microstructure**, and **adversarial financial systems**.

Each project introduces a new mathematical or strategic concept, gradually assembling a toolkit for solving increasingly complex financial problems — culminating in a full autonomous execution agent.

---

## 🗺️ Table of Contents

- [Project Structure](#-project-structure)
- [Curriculum Roadmap](#-curriculum-roadmap)
- [Final Capstone — Operation Dark Pool](#-final-capstone--operation-dark-pool)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Learning Outcomes](#-learning-outcomes)
- [Roadmap Status](#-roadmap-status)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📂 Project Structure

```
equilibrium-gambit/
│
├── 01_probability_foundations/
│   ├── law_of_large_numbers.py
│   ├── random_walks.py
│   └── notes.md
│
├── 02_gamblers_ruin/
│   ├── gamblers_ruin_sim.py
│   ├── markov_chain_model.py
│   └── notes.md
│
├── 03_kelly_criterion/
│   ├── kelly_simulator.py
│   ├── bankroll_growth_plot.py
│   └── notes.md
│
├── 04_monte_carlo_finance/
│   ├── monte_carlo_option_pricing.py
│   ├── geometric_brownian_motion.py
│   └── notes.md
│
├── 05_bayesian_inference/
│   ├── bayesian_updater.py
│   ├── poker_belief_tracker.py
│   └── notes.md
│
├── 06_game_theory_nash/
│   ├── mixed_strategy_solver.py
│   ├── bluffing_simulator.py
│   └── notes.md
│
├── 07_stochastic_processes/
│   ├── markov_chain_market_model.py
│   ├── martingales.py
│   └── notes.md
│
├── 08_algo_trading_basics/
│   ├── backtester.py
│   ├── mean_reversion_strategy.py
│   └── notes.md
│
├── capstone_operation_dark_pool/
│   ├── execution_agent.py
│   ├── belief_engine.py          # Bayesian belief updates on market state
│   ├── nash_policy.py            # Mixed-strategy equilibrium execution policy
│   ├── market_simulator.py       # Adversarial HFT / predatory trader simulation
│   ├── slippage_analysis.py
│   └── report.ipynb
│
├── utils/
│   ├── plotting.py
│   └── stats_helpers.py
│
├── requirements.txt
└── README.md
```

---

## 🧭 Curriculum Roadmap

| # | Module | Core Concepts | Deliverable |
|---|--------|----------------|-------------|
| 1 | **Probability Foundations** | Random variables, distributions, Law of Large Numbers, random walks | Simulation showing convergence to expected value |
| 2 | **Gambler's Ruin** | Markov chains, absorbing states, ruin probability | Interactive ruin-probability simulator |
| 3 | **Kelly Criterion** | Optimal bet sizing, bankroll growth, log-utility | Bankroll growth visualizer across staking strategies |
| 4 | **Monte Carlo in Finance** | Geometric Brownian Motion, option pricing, variance reduction | Monte Carlo option pricer vs. Black-Scholes |
| 5 | **Bayesian Inference** | Priors, likelihoods, posterior updates, sequential belief revision | Belief-tracking agent for hidden-information games |
| 6 | **Game Theory & Nash Equilibria** | Mixed strategies, best response, signaling, bluffing | Nash-equilibrium solver + bluffing simulator |
| 7 | **Stochastic Processes** | Markov chains, martingales, stopping times | Market-state Markov model |
| 8 | **House Edge & Betting Strategies** | Expected value, variance, edge vs. volatility | Casino-game EV/variance analyzer |
| 9 | **Algorithmic Trading Basics** | Backtesting, mean reversion, market microstructure | Strategy backtester with performance metrics |
| 🏁 | **Capstone: Operation Dark Pool** | All of the above, integrated | Autonomous adversarial execution agent |

---

## 🏆 Final Capstone — Operation Dark Pool

The program culminates in **Operation Dark Pool**: an **autonomous execution agent** designed to intelligently liquidate large institutional orders in an adversarial market, while minimizing detection and exploitation by predatory high-frequency traders.

**Core components:**

- **🧠 Bayesian Belief Engine** — continuously updates beliefs about the true market regime (e.g., presence of predatory HFT activity) as new order-flow and price data arrive.
- **♟️ Mixed-Strategy Nash Policy** — treats execution scheduling as a game against adversarial market participants, randomizing order size/timing to avoid exploitable patterns.
- **⚙️ Adaptive Execution Policy** — dynamically balances speed of execution against market impact and slippage, informed by the belief engine and equilibrium policy.
- **📉 Adversarial Market Simulator** — a synthetic market populated with predatory strategies (front-running, spoofing-like behavior) used to stress-test the agent.
- **📊 Slippage & Performance Analysis** — benchmarks the agent's execution cost against naive strategies (TWAP, VWAP) and a "no-adaptation" baseline.

**Goal:** minimize market impact and execution slippage while outperforming predatory strategies — demonstrating that the probabilistic and game-theoretic tools built throughout the program compose into a coherent, adaptive trading agent.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10+ |
| Numerical Computing | NumPy, SciPy |
| Data Handling | Pandas |
| Visualization | Matplotlib, Seaborn |
| Simulation | Monte Carlo methods, custom Markov Chain engines |
| Optimization / Game Theory | SciPy `optimize`, custom Nash equilibrium solvers |
| Notebooks | Jupyter (for capstone analysis/report) |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/equilibrium-gambit.git
cd equilibrium-gambit

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run a module, e.g. the Kelly Criterion simulator
python 03_kelly_criterion/kelly_simulator.py

# Run the capstone agent against the market simulator
python capstone_operation_dark_pool/execution_agent.py
```

**`requirements.txt`**
```
numpy
pandas
scipy
matplotlib
seaborn
jupyter
```

---

## 🎯 Learning Outcomes

By completing this program, you will be able to:

- Reason rigorously about probability, expectation, and variance in financial contexts.
- Simulate stochastic processes (random walks, Markov chains, Brownian motion) from scratch.
- Apply the Kelly Criterion and understand optimal bet-sizing under uncertainty.
- Price derivatives using Monte Carlo methods and validate against closed-form models.
- Update beliefs rigorously using Bayesian inference in sequential, hidden-information settings.
- Compute and reason about mixed-strategy Nash equilibria in adversarial games.
- Design and backtest simple algorithmic trading strategies.
- Integrate probabilistic reasoning and game theory into a single adaptive execution agent.

---

## 📌 Roadmap Status

- [x] Module 1 — Probability Foundations
- [x] Module 2 — Gambler's Ruin
- [x] Module 3 — Kelly Criterion
- [ ] Module 4 — Monte Carlo in Finance
- [ ] Module 5 — Bayesian Inference
- [ ] Module 6 — Game Theory & Nash Equilibria
- [ ] Module 7 — Stochastic Processes
- [ ] Module 8 — House Edge & Betting Strategies
- [ ] Module 9 — Algorithmic Trading Basics
- [ ] 🏁 Capstone — Operation Dark Pool

> Update the checkboxes above as modules are completed.

---

## 🤝 Contributing

This is primarily a personal learning project, but suggestions, issue reports, and pull requests around bug fixes, additional visualizations, or alternative solver implementations are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/monte-carlo-variance-reduction`)
3. Commit your changes
4. Open a pull request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center"><i>Built as part of a self-driven journey into quantitative finance and game theory.</i></p>
