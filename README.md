# Geometric Brownian Motion: Modelling and Simulation of Stock Prices

## Overview

This project investigates the applicability of **Geometric Brownian Motion (GBM)** in modelling stock price dynamics using historical market data.

The study analyzes four publicly traded companies — General Electric (GE), Johnson & Johnson (JNJ), JPMorgan Chase (JPM), and Microsoft (MSFT) — over the period **January 2018 to January 2023**.

The primary objective is to estimate the drift and volatility parameters of the GBM process using two approaches, compare their estimates, and evaluate how effectively the model reproduces observed stock price behaviour through synthetic simulations.

## Mathematical Framework

Geometric Brownian Motion is a continuous-time stochastic process commonly used to model asset prices. It is governed by the stochastic differential equation:

\[
dS_t = \mu S_t\,dt + \sigma S_t\,dW_t
\]

where:

- \(S_t\) is the stock price at time \(t\).
- \(\mu\) is the annualized drift coefficient.
- \(\sigma\) is the annualized volatility.
- \(W_t\) is a standard Wiener process.

The corresponding discrete-time evolution is:

\[
S_{t+\Delta t} =
S_t \exp\left[
\left(\mu-\frac{\sigma^2}{2}\right)\Delta t
+\sigma\sqrt{\Delta t}\,Z_t
\right]
\]

where \(Z_t\sim\mathcal{N}(0,1)\).

The project uses daily observations with:

\[
\Delta t = \frac{1}{252}
\]

assuming approximately 252 trading days per year.

## Methodology

### 1. Historical Data Collection

Historical daily closing prices are retrieved using the `yfinance` library for the following stocks:

| Company | Ticker |
|---|---|
| General Electric | GE |
| Johnson & Johnson | JNJ |
| JPMorgan Chase | JPM |
| Microsoft | MSFT |

**Observation period:** January 1, 2018 – January 1, 2023.

The historical price series are plotted to examine their evolution over the observation period.

### 2. Log-Return Analysis

Daily logarithmic returns are calculated using:

\[
r_t = \ln\left(\frac{S_t}{S_{t-1}}\right)
\]

For each stock, the following statistical quantities are computed:

- Mean daily log return
- Variance and standard deviation of log returns
- Minimum and maximum daily returns

The empirical return distributions are also compared with Gaussian distributions to investigate the normality assumption underlying GBM.

### 3. Parameter Estimation

The drift (\(\mu\)) and volatility (\(\sigma\)) parameters are estimated using two approaches.

**A. Direct Statistical Estimation**

Using the sample mean and variance of daily log returns:

\[
\hat{\sigma} = \sqrt{\frac{\operatorname{Var}(r_t)}{\Delta t}}
\]

\[
\hat{\mu} =
\frac{\overline{r}}{\Delta t}
+\frac{\hat{\sigma}^2}{2}
\]

This provides direct estimates of the annualized GBM parameters.

**B. Maximum A Posteriori (MAP) Estimation**

A two-dimensional parameter grid is constructed over the ranges:

- Drift: \(-0.5 \leq \mu \leq 1.0\)
- Volatility: \(0.01 \leq \sigma \leq 0.6\)

For each parameter pair, the log-likelihood of the observed daily returns is evaluated under the Gaussian GBM return model:

\[
r_t \sim \mathcal{N}
\left(
\left(\mu-\frac{\sigma^2}{2}\right)\Delta t,
\sigma^2\Delta t
\right)
\]

The parameter pair maximizing the log-likelihood is selected:

\[
(\mu_{\mathrm{MAP}},\sigma_{\mathrm{MAP}})
=
\underset{\mu,\sigma}{\arg\max}\;
\log L(\mu,\sigma\mid r)
\]

**Implementation note:** The current implementation sets the log-posterior equal to the log-likelihood, effectively assuming a uniform prior over the searched parameter grid. Thus, the numerical optimization is equivalent to a grid-based maximum-likelihood estimate within the specified parameter ranges.

### 4. Synthetic GBM Simulations

Using the directly estimated drift and volatility parameters, 50 independent synthetic stock price trajectories are generated for each company.

Each trajectory evolves according to:

\[
S_{t+\Delta t} =
S_t\exp\left[
\left(\hat{\mu}-\frac{\hat{\sigma}^2}{2}\right)\Delta t
+\hat{\sigma}\sqrt{\Delta t}\,Z_t
\right]
\]

The simulated trajectories are plotted alongside the actual historical stock prices to visually assess how well the GBM model captures observed price dynamics.

### 5. Comparison of Parameter Estimates

The direct statistical estimates are compared against the grid-based MAP estimates for all four stocks.

Separate comparison plots are generated for:

- Annualized drift (\(\mu\))
- Annualized volatility (\(\sigma\))

This allows us to examine the consistency between the two estimation approaches.

## Results and Visualizations

The notebook generates the following visualizations for each stock:

| Visualization | Description |
|---|---|
| Historical Stock Prices | Daily closing price evolution |
| Return Time Series | Temporal variation in daily log returns |
| Return Distributions | Empirical return distribution compared with a Gaussian GBM distribution |
| Real vs Synthetic Paths | Historical price trajectory compared with 50 simulated GBM paths |

Additionally, two aggregate plots compare direct and MAP estimates of drift and volatility across all four companies.

## Technologies Used

- **Python** – Computational implementation
- **NumPy** – Numerical computations and stochastic simulations
- **Pandas** – Historical data processing and statistical analysis
- **yfinance** – Historical stock market data retrieval
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **SciPy** – Gaussian probability density calculations

## Installation and Execution

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies

```bash
pip install numpy pandas yfinance matplotlib seaborn scipy jupyter
```

### 3. Run the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `PHY502_GBM_Project.ipynb` and execute the cells sequentially.

**Note:** An active internet connection is required to retrieve historical stock market data through Yahoo Finance.

## Project Structure

```text
.
├── PHY502_GBM_Project.ipynb
└── README.md
```

Running the notebook generates stock-specific plots and aggregate parameter comparison plots in the working directory.

## Conclusion

This project provides a computational investigation of Geometric Brownian Motion as a stochastic model for stock price evolution.

By combining historical market data, statistical parameter estimation, Gaussian distribution analysis, and Monte Carlo-style trajectory simulations, the study examines the extent to which GBM can reproduce the observed behaviour of different stocks.

The comparison between direct and grid-based parameter estimates also provides insight into the consistency of different estimation approaches under the GBM framework.

---

*Academic Project | PHY502 – Computational Physics*
