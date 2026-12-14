# tax-aware-portfolio-analytics
End-to-end portfolio analytics, risk decomposition, tax-loss harvesting, and constrained portfolio optimization using Python.
# Tax-Aware Portfolio Analytics & Optimization

An independent quantitative research project integrating portfolio performance analytics, risk decomposition, tax-loss harvesting (TLH), and constrained portfolio optimization.

Inspired by Wealthfront's direct indexing methodology, this project explores how portfolio-level optimization can improve tax efficiency while maintaining benchmark alignment.

## Key Results

Using a hypothetical $100,000 equity portfolio benchmarked against the S&P 500 (SPY):

- **100% harvesting rate** of available tax losses ($7,042.82).
- **$2,112.85 in estimated tax benefits**, equivalent to 2.06% of portfolio value.
- **26.7% reduction in estimated tracking error** relative to the original portfolio.
- **19.4% reduction in estimated tracking error** relative to the full-harvesting baseline, without sacrificing estimated tax benefits.

### Strategy Comparison

| Metric | No TLH | Baseline TLH | Optimized TLH |
|---|---:|---:|---:|
| Harvesting Rate | 0% | 100% | 100% |
| Harvested Loss | $0 | $7,042.82 | $7,042.82 |
| Estimated Tax Benefit | $0 | $2,112.85 | $2,112.85 |
| Tax Alpha Proxy | 0.00% | 2.06% | 2.06% |
| Ex-Ante Tracking Error | 7.31% | 6.65% | **5.36%** |

## Research Report & Notebook

- [Full Research Report (PDF)](Project_%20Tax-Aware%20Portfolio%20Analytics%20%281%29.pdf)
- [Jupyter Notebook](portfolio.ipynb)

## Research Framework

### 1. Portfolio Construction

- Constructed a $100,000 equity portfolio using 10 representative securities across seven GICS sectors.
- Derived target allocations from historical S&P 500 sector and constituent weights.
- Implemented whole-share allocation and cash management.

### 2. Portfolio Performance Analytics

- Calculated absolute returns, benchmark-relative returns, and dividend contributions.
- Conducted security-level and monthly performance attribution.
- Identified Q4 performance deterioration and YTD benchmark underperformance of 153 basis points.

### 3. Portfolio Risk Analysis

- Evaluated portfolio concentration using HHI and top-holding weights.
- Calculated annualized volatility, maximum drawdown, Sharpe ratio, tracking error, and information ratio.
- Applied CAPM regression to estimate beta and Jensen's alpha.
- Conducted covariance-based risk decomposition, identifying that approximately 30% of portfolio capital contributed over 53% of estimated portfolio volatility.

### 4. Tax-Loss Harvesting & Portfolio Optimization

- Identified and quantified unrealized capital losses.
- Evaluated 12 replacement candidates using historical pairwise tracking error.
- Established a full-harvesting baseline strategy.
- Developed a constrained optimization model across 21 securities using SLSQP.
- Conducted sensitivity analysis to evaluate the tax-risk trade-off and selected alpha = 0.2.
- Compared the optimized strategy against both the original portfolio and the full-harvesting baseline.

## Optimization Methodology

The optimization framework jointly determines harvesting and reinvestment decisions by balancing estimated tax benefits against benchmark-relative risk.

$$
\min_{\mathbf{w}}
\left[
TE^2(\mathbf{w}) -
\alpha \cdot TaxAlpha(\mathbf{w})
\right]
$$

Portfolio constraints include:

- Long-only positions
- Full investment
- Maximum security weight of 20%
- Sector allocation drift within ±2 percentage points
- Fixed cash allocation
- Sell-only harvesting candidates
- Buy-only replacement securities

## Technical Stack

- **Python**
- **Pandas & NumPy:** Data processing and portfolio calculations
- **Matplotlib & Seaborn:** Data visualization
- **SciPy:** Statistical analysis and constrained optimization
- **yfinance:** Historical market data

## Repository Structure

```
tax-aware-portfolio-analytics/
├── README.md
├── portfolio.ipynb
├── portfolio_analytics_report.pdf
└── requirements.txt
```

## Getting Started

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Open `portfolio.ipynb` in Jupyter Notebook or VS Code and execute the cells sequentially.

Historical analysis period: January 1, 2026 – December 11, 2026.

## Data Sources & References

- [S&P Dow Jones Indices](https://www.spglobal.com/spdji/) — Historical benchmark sector weights.
- BlackRock S&P 500 Index Master Portfolio — Historical constituent weights.
- [Yahoo Finance](https://finance.yahoo.com/) — Historical equity and ETF market data.
- [FRED — DGS3MO](https://fred.stlouisfed.org/series/DGS3MO) — Risk-free rate.
- [Wealthfront Direct Indexing Methodology](https://research.wealthfront.com/whitepapers/s-p-500-direct/) — Tax-aware optimization framework.

## Research Disclaimer

This project is an independent research study for educational and analytical purposes. Results are hypothetical and based on historical data without out-of-sample validation. Estimated tax benefits assume a 30% effective tax rate and full utilization of harvested losses. Transaction costs, future tax liabilities, and comprehensive wash-sale compliance are not modeled.

## Author

**Yi Sun**

M.A. in Statistics, Columbia University
