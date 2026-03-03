# Monte Carlo Option Pricing Simulator

## Overview
This project is a finance-focused simulation tool for pricing European call and put options using Monte Carlo methods. It models stock price dynamics with Geometric Brownian Motion (GBM), estimates derivative prices from simulated payoffs at maturity, and compares those estimates against the Black-Scholes analytical solution.

I built this project to explore stochastic calculus more deeply because it is one of the most important mathematical foundations in finance. A tool based on this same idea is already incorporated into my application, **Calcstat**, under the **Stochastic Calculus** category. This standalone implementation gave me a way to study the model in a more direct, transparent, and technically rigorous way.

This repository is not just a pricing demo. It is a focused quantitative finance project that shows how mathematical modeling, probability, and software engineering come together in real financial analysis.

## Why It Matters In Finance
Monte Carlo methods are fundamental in financial engineering because they allow us to price derivatives by simulating many possible future market outcomes. They are especially valuable when:

- closed-form solutions are unavailable or difficult to derive
- the payoff structure becomes more complex
- simulation is needed for scenario analysis and risk intuition

By combining Monte Carlo pricing with Black-Scholes validation, this project demonstrates both numerical and analytical approaches to derivatives pricing, which is a core competency in quantitative finance, trading systems, and risk modeling.

## What This Project Demonstrates
- Understanding of stochastic processes used in asset price modeling
- Practical implementation of risk-neutral Monte Carlo simulation
- Knowledge of European option pricing mechanics
- Ability to validate a numerical model against an analytical benchmark
- Experience turning financial mathematics into clean, working software

## Core Features
- Simulates stock price paths using Geometric Brownian Motion
- Prices European call and put options via Monte Carlo estimation
- Computes Black-Scholes analytical prices for benchmarking
- Visualizes simulated stock paths in a clean static chart
- Compares numerical and analytical results side by side

## Financial Model

### Geometric Brownian Motion
The stock price process is modeled as:

$$
S_t = S_0 \exp\left((r - 0.5\sigma^2)t + \sigma W_t\right)
$$

Where:
- $S_t$ is the stock price at time $t$
- $S_0$ is the initial stock price
- $r$ is the risk-free rate
- $\sigma$ is the volatility
- $W_t$ is Brownian motion

This is the standard continuous-time model used in the Black-Scholes framework for asset price evolution under a risk-neutral measure.

### Monte Carlo European Option Pricing
After simulating many possible price paths, the option price is estimated as the discounted expected payoff at maturity.

Call payoff:

$$
\max(S_T - K, 0)
$$

Put payoff:

$$
\max(K - S_T, 0)
$$

Monte Carlo estimator:

$$
V_0 = e^{-rT}\mathbb{E}^{Q}[\text{payoff}]
$$

In practice, this expectation is approximated by averaging the simulated payoffs across all generated scenarios.

### Black-Scholes Analytical Price
To benchmark the simulation, the project also computes the Black-Scholes closed-form price.

European call:

$$
C = S_0 N(d_1) - K e^{-rT} N(d_2)
$$

European put:

$$
P = K e^{-rT} N(-d_2) - S_0 N(-d_1)
$$

Where:

$$
d_1 = \frac{\ln(S_0/K) + (r + 0.5\sigma^2)T}{\sigma\sqrt{T}}
$$

$$
d_2 = d_1 - \sigma\sqrt{T}
$$

This gives an analytical benchmark for the same pricing assumptions, making it possible to evaluate the quality and convergence of the Monte Carlo estimate.

## Tech Stack
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy

## Project Structure
- `main.py`: Runs the simulation, computes the option prices, and renders the final chart
- `utils.py`: Contains the GBM simulation, Monte Carlo pricing function, and Black-Scholes model
- `requirements.txt`: Project dependencies
- `README.md`: Project documentation

## Running The Project
1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Run the simulator:

```bash
python main.py
```

## Recruiter Perspective
This project is a strong example of applied quantitative finance and technical problem solving. It shows the ability to:

- translate financial theory into working code
- build a numerical pricing engine grounded in stochastic modeling
- validate results against a recognized analytical standard
- create tools that are relevant to derivatives pricing and financial analytics

It also reflects product-level thinking. Since a related version of this tool is already integrated into my app, **Calcstat**, this project demonstrates not only theoretical understanding, but also the ability to turn quantitative finance concepts into useful software features.

## License
MIT
