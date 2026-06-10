# Portfolio-optimization-
*Constructs and compares MPT, Black-Litterman, and Risk Parity portfolios on SPY, GLD,  and VNQ (2018–Present) — including efficient frontier optimisation, Bayesian return  blending, equal risk contribution, and a full performance comparison across Sharpe,  volatility, and maximum drawdown.*
# Portfolio Optimisation — MPT, Black-Litterman & Risk Parity

Systematic comparison of three quantitative portfolio construction frameworks 
applied to a global asset universe: US Equities (SPY), Gold (GLD), and Real Estate (VNQ).

## Frameworks Implemented

### 1. Modern Portfolio Theory (Markowitz, 1952)
- Efficient frontier via mean-variance optimisation (200 target return levels)
- Minimum Variance portfolio — lowest achievable volatility
- Maximum Sharpe portfolio — tangency portfolio on the Capital Market Line
- No short-selling constraints (long-only)

### 2. Black-Litterman Model
- Reverse-optimisation of equilibrium returns (Π = δΣw_mkt) from market-cap weights
- Two investor views expressed: SPY outperforms VNQ by 4% (relative); GLD returns 6% (absolute)
- Posterior return estimate via Bayes' theorem blending equilibrium and views
- BL weights fed into Max Sharpe optimiser

### 3. Risk Parity (Equal Risk Contribution)
- Each asset contributes exactly 1/N = 33.3% of total portfolio risk
- Objective: minimise Σ(RC_i/σ_p − 1/N)²
- Solved via SLSQP with multi-start initialisation for global convergence
- Weights inversely proportional to asset volatility

## Results

| Portfolio | Return | Volatility | Sharpe | Max Drawdown |
|-----------|--------|------------|--------|--------------|
| Equal Weight | 12.82% | 14.61% | 0.74 | -27.75% |
| Min Variance | 14.74% | 13.21% | 0.96 | -19.49% |
| Max Sharpe | 15.25% | 13.25% | 1.00 | -18.76% |
| Black-Litterman | 6.63% | 13.74% | 0.34 | -21.03% |
| Risk Parity | 13.34% | 13.76% | 0.82 | -24.29% |

## Key Findings
- Max Sharpe achieves Sharpe of 1.00 with the lowest drawdown (-18.76%), 
  concentrating in SPY and GLD and entirely excluding VNQ
- Risk Parity delivers competitive risk-adjusted returns (Sharpe 0.82) with 
  perfect risk balance — more robust to return forecast errors than MPT
- GLD's near-zero correlation with SPY (0.11) makes it the most valuable 
  diversifier — every optimised strategy overweights it vs equal weight
- Black-Litterman produces conservative forward-looking weights anchored to 
  market equilibrium — lower Sharpe reflects prudence, not poor construction
- Naive equal weighting is dominated by every optimised strategy across all metrics

## Visualisations
- Asset correlation heatmap
- Efficient frontier with Capital Market Line and all five portfolio overlays

## Tech Stack
- Python 3, Jupyter Notebook
- `yfinance` — price data
- `numpy`, `pandas` — data manipulation
- `scipy.optimize` — portfolio optimisation (SLSQP)
- `matplotlib`, `seaborn` — visualisation

## How to Run
```bash
git clone https://github.com/Rachit267/portfolio-optimisation
cd portfolio-optimisation
pip install numpy pandas scipy matplotlib seaborn yfinance
jupyter notebook portfolio_optimisation.ipynb
