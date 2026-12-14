# Geometric Brownian Motion: Modelling and Simulation of Stock Prices

## Overview

This project investigates the applicability of **Geometric Brownian Motion (GBM)** in modelling stock price dynamics using historical market data.

The study analyzes four publicly traded companies — General Electric (GE), Johnson & Johnson (JNJ), JPMorgan Chase (JPM), and Microsoft (MSFT) — over the period **January 2018 to January 2023**.

The primary objectives are to estimate the drift and volatility parameters of the GBM process using two different approaches, compare the resulting estimates, analyze the statistical distribution of stock returns, and evaluate how effectively GBM reproduces observed stock price behaviour through synthetic simulations.

## Mathematical Framework

Geometric Brownian Motion is a continuous-time stochastic process commonly used to model asset prices. It is governed by the stochastic differential equation:

$$
dS_t = \mu S_t\,dt + \sigma S_t\,dW_t
$$

where:

- $S_t$ is the stock price at time $t$.
- $\mu$ is the annualized drift coefficient.
- $\sigma$ is the annualized volatility.
- $W_t$ is a standard Wiener process.

The corresponding discrete-time evolution is:

$$
S_{t+\Delta t} =
S_t \exp\left[
\left(\mu-\frac{\sigma^2}{2}\right)\Delta t
+\sigma\sqrt{\Delta t}\,Z_t
\right]
$$

where $Z_t \sim \mathcal{N}(0,1)$ represents an independent standard normal random variable.

The project uses daily observations with:

$$
\Delta t = \frac{1}{252}
$$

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

The historical closing price series are plotted to examine their evolution over the observation period.

### 2. Log-Return Analysis

Daily logarithmic returns are calculated using:

$$
r_t = \ln\left(\frac{S_t}{S_{t-1}}\right)
$$

For each stock, the following statistical quantities are computed:

- Mean daily log return.
- Variance of daily log returns.
- Standard deviation of daily log returns.
- Minimum and maximum daily returns.

The empirical return distributions are also examined using histograms and kernel density estimation (KDE), and compared with a Gaussian distribution having the same empirical mean and standard deviation.

This provides a way to investigate the normality assumption underlying the GBM framework.

### 3. Parameter Estimation

The drift ($\mu$) and volatility ($\sigma$) parameters are estimated using two approaches.

#### A. Direct Statistical Estimation

Using the sample mean and variance of daily log returns, the annualized volatility is estimated as:

$$
\hat{\sigma} =
\sqrt{\frac{\operatorname{Var}(r_t)}{\Delta t}}
$$

The annualized drift is subsequently calculated as:

$$
\hat{\mu} =
\frac{\overline{r}}{\Delta t}
+\frac{\hat{\sigma}^2}{2}
$$

where $\overline{r}$ represents the sample mean of daily log returns.

These estimates provide the drift and volatility parameters directly from the observed historical data.

#### B. Maximum A Posteriori (MAP) Estimation

A two-dimensional parameter grid is constructed to estimate the drift and volatility parameters by maximizing the log-likelihood of the observed returns.

The parameter search ranges are:

- Drift: $-0.5 \leq \mu \leq 1.0$
- Volatility: $0.01 \leq \sigma \leq 0.6$

A grid of **300 values for each parameter** is used, resulting in a two-dimensional search over 90,000 parameter combinations.

Under the GBM model, the daily log returns follow:

$$
r_t \sim \mathcal{N}\left(
\left(\mu-\frac{\sigma^2}{2}\right)\Delta t,
\sigma^2\Delta t
\right)
$$

For each parameter pair $(\mu,\sigma)$, the log-likelihood is evaluated as:

$$
\begin{aligned}
\log L(\mu,\sigma\mid r)
= \sum_t \Bigg[
&-\frac{1}{2}\ln(2\pi\sigma^2\Delta t)\\
&-\frac{
\left(r_t-(\mu-\frac{\sigma^2}{2})\Delta t\right)^2
}{
2\sigma^2\Delta t
}
\Bigg]
\end{aligned}
$$

The parameter pair maximizing the log-likelihood is selected:

$$
(\mu_{\mathrm{MAP}},\sigma_{\mathrm{MAP}})
=
\underset{(\mu,\sigma)}{\arg\max}
\log L(\mu,\sigma\mid r)
$$

**Implementation note:** In the current implementation, the log-posterior is set equal to the log-likelihood, effectively assuming a uniform prior over the searched parameter grid. Consequently, the procedure is equivalent to grid-based maximum-likelihood estimation within the specified parameter ranges.

### 4. Return Distribution Analysis

The empirical distribution of daily log returns is examined for each stock.

Three representations are plotted together:

- Histogram of empirical daily log returns.
- Kernel density estimate (KDE) of the empirical distribution.
- Theoretical Gaussian probability density function using the empirical mean and standard deviation.

The Gaussian probability density is given by:

$$
f(r) =
\frac{1}{\sqrt{2\pi s^2}}
\exp\left[
-\frac{(r-\overline{r})^2}{2s^2}
\right]
$$

where $\overline{r}$ and $s$ are the empirical mean and standard deviation of daily log returns, respectively.

This comparison helps assess how closely the observed return distributions approximate a Gaussian distribution.

### 5. Synthetic GBM Simulations

Using the directly estimated drift and volatility parameters, **50 independent synthetic stock price trajectories** are generated for each company.

Each trajectory evolves according to:

$$
S_{t+\Delta t} =
S_t\exp\left[
\left(\hat{\mu}-\frac{\hat{\sigma}^2}{2}\right)\Delta t
+\hat{\sigma}\sqrt{\Delta t}\,Z_t
\right]
$$

where each $Z_t$ is sampled independently from a standard normal distribution.

The synthetic trajectories are plotted alongside the actual historical stock prices to visually assess how well the GBM model reproduces observed price dynamics.

### 6. Comparison of Parameter Estimates

The direct statistical estimates are compared against the grid-based MAP estimates for all four stocks.

Separate comparison plots are generated for:

- Annualized drift ($\mu$).
- Annualized volatility ($\sigma$).

The comparison provides insight into the consistency of the two estimation approaches.

A consolidated results table is also generated, containing the descriptive statistics of returns and both sets of parameter estimates for each stock.

## Results and Visualizations

The notebook generates the following visualizations for each stock:

| Visualization | Description |
|---|---|
| Historical Stock Prices | Daily closing price evolution over the observation period. |
| Return Time Series | Temporal variation in daily logarithmic returns. |
| Return Distributions | Empirical return histogram and KDE compared with a Gaussian probability density. |
| Real vs Synthetic Paths | Historical stock price trajectory compared with 50 simulated GBM trajectories. |

Additionally, two aggregate plots are generated:

1. **Drift Comparison:** Direct estimates versus GBM (MAP) estimates.
2. **Volatility Comparison:** Direct estimates versus GBM (MAP) estimates.

A consolidated parameter estimation table is also displayed for all four stocks.

## Technologies Used

- **Python** – Computational implementation.
- **NumPy** – Numerical computations and stochastic simulations.
- **Pandas** – Historical data processing and statistical analysis.
- **yfinance** – Historical stock market data retrieval.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization and KDE estimation.
- **SciPy** – Gaussian probability density calculations.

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
├── README.md
│
├── GE.png
├── GE RTS.png
├── GE Distributions.png
├── GE Real vs Synthetic.png
│
├── JNJ.png
├── JNJ RTS.png
├── JNJ Distributions.png
├── JNJ Real vs Synthetic.png
│
├── JPM.png
├── JPM RTS.png
├── JPM Distributions.png
├── JPM Real vs Synthetic.png
│
├── MSFT.png
├── MSFT RTS.png
├── MSFT Distributions.png
├── MSFT Real vs Synthetic.png
│
├── Drift Comparison.png
└── Volatility Comparison.png
```

The image files are generated automatically when the notebook is executed.

## Conclusion

This project provides a computational investigation of Geometric Brownian Motion as a stochastic model for stock price evolution.

By combining historical market data, statistical parameter estimation, return distribution analysis, and stochastic trajectory simulations, the study examines the extent to which GBM can reproduce the observed behaviour of different stocks.

The comparison between direct statistical and grid-based maximum-likelihood parameter estimates further provides insight into the consistency of different estimation approaches under the GBM framework.

---

*Academic Project | PHY502 – Computational Physics*
