# Value at Risk and Expected Shortfall: Backtesting, GARCH and a 2008 Stress Test

A Python project that measures the market risk of a 12-asset multi-asset portfolio with four VaR / Expected Shortfall (ES) methods, backtests them out of sample, tests whether a GARCH volatility model fixes the problems the backtest finds, and replays the 2008 financial crisis to see how far pre-crisis risk numbers understated what happened.

**Notebook:** [`VaR_ES_Stress_Test.ipynb`](VaR_ES_Stress_Test.ipynb) (all outputs are saved, so it renders on GitHub without running)

## Questions the project answers

1. Are the portfolio's daily returns normally distributed, and what does that mean for each VaR method?
2. Do the methods produce the right number of breaches out of sample (Kupiec test), and do breaches arrive at random or in clusters (Christoffersen test)?
3. Does a GARCH(1,1) model with Student-t innovations reduce breach clustering?
4. How badly would VaR and ES calculated in the 250 days before September 2008 have understated the losses of the 2008 crisis?

## Portfolio

Fixed strategic weights, daily rebalancing, no transaction costs. Weights are not optimised or fitted to the data.

| Ticker | Holding | Weight |
|---|---|---|
| SPY | US large cap | 20% |
| AAPL | Apple | 8% |
| JPM | JPMorgan | 7% |
| XOM | Exxon | 5% |
| CAT | Caterpillar | 5% |
| EFA | Developed ex-US equity | 10% |
| EEM | Emerging markets equity | 5% |
| VNQ | US REITs | 5% |
| TLT | Long Treasuries | 15% |
| LQD | Investment-grade credit | 10% |
| GLD | Gold | 5% |
| DBC | Commodities | 5% |

Prices are adjusted closes from Yahoo Finance via `yfinance`. Returns are daily simple returns.

## Methods

| Method | How VaR / ES is obtained |
|---|---|
| Historical simulation | Percentile of past portfolio returns; ES is the average of returns beyond it |
| Parametric (normal) | Portfolio mean and volatility from the covariance matrix, normal quantile and closed-form ES |
| Student-t | Student-t fitted to portfolio returns, with closed-form t quantile and ES |
| Monte Carlo | 100,000 correlated one-day scenarios (Cholesky factor of the covariance matrix), percentile and tail average of simulated portfolio returns |
| GARCH-normal, GARCH-t | One-step-ahead volatility from a rolling 250-day GARCH(1,1) refit every day, turned into a daily VaR with a normal or standardised Student-t quantile |

Confidence levels are 99%, 97.5% and 95% for the in-sample estimates, and 99% and 95% for backtesting and stress testing. VaR and ES are reported as positive losses. The nominal figures use a £1m portfolio.

**Backtests used**

- **Kupiec test:** is the breach frequency consistent with 1 − confidence level?
- **Christoffersen test:** are breaches independent through time, or does a breach make another more likely?
- **Realised shortfall:** the average portfolio return on breach days. This is an informal check on ES, not a formal ES test.

## Results

### 1. The returns are not normal

Estimation window: 2018 to 2022.

- Excess kurtosis **12.01**, skew **-0.70**, Jarque-Bera p-value effectively 0.
- 10 days more than 3 standard deviations below the mean, against about 1.6 expected under normality.
- The QQ plot departs from the normal line in both tails.

![Return distribution](figures/01_return_distribution.png)
![QQ plot](figures/02_qq_plot.png)

### 2. In-sample VaR and ES (2018 to 2022)

| Method | 99% VaR | 95% VaR | 99% ES | 95% ES |
|---|---|---|---|---|
| Historical | 2.42% | 1.43% | 4.15% | 2.24% |
| Parametric | 2.14% | 1.50% | 2.46% | 1.89% |
| Student-t | 2.50% | 1.26% | 3.90% | 2.12% |
| Monte Carlo | 2.14% | 1.51% | 2.45% | 1.89% |

The normal-based methods look reasonable on VaR but understate ES at 99% by about 40% against historical (2.46% against 4.15%): the tail beyond VaR is much worse than a normal distribution implies.

### 3. Backtest, January 2020 to June 2026 (1,629 days)

VaR values were estimated on 2018 to 2022 and held fixed.

| Method | Level | Breaches (expected) | Breach rate | Kupiec p | Christoffersen p |
|---|---|---|---|---|---|
| Historical | 99% | 15 (16.3) | 0.92% | 0.745 | 0.006 |
| Parametric | 99% | 17 (16.3) | 1.04% | 0.861 | 0.011 |
| Student-t | 99% | 14 (16.3) | 0.86% | 0.559 | 0.005 |
| Monte Carlo | 99% | 17 (16.3) | 1.04% | 0.861 | 0.011 |
| Historical | 95% | 62 (81.5) | 3.81% | 0.021 | 0.0004 |
| Parametric | 95% | 51 (81.5) | 3.13% | 0.0002 | 0.0009 |
| Student-t | 95% | 80 (81.5) | 4.91% | 0.869 | 0.019 |
| Monte Carlo | 95% | 51 (81.5) | 3.13% | 0.0002 | 0.0009 |

- At 99% every method has about the expected number of breaches.
- At 95% the normal-based methods are too conservative (3.13% against 5%), and the Student-t is the best calibrated.
- Every method rejects independence at the 5% level: breaches cluster in high-volatility periods.

![Breaches 99%](figures/04_backtest_breaches_99.png)
![Breaches 95%](figures/03_backtest_breaches_95.png)

### 4. GARCH extension

GARCH(1,1), zero mean, Student-t innovations, rolling 250-day window refit every day, same 1,629 test days.

| Method | Level | Breaches (expected) | Breach rate | Kupiec p | Christoffersen p |
|---|---|---|---|---|---|
| GARCH-normal | 99% | 31 (16.3) | 1.90% | 0.001 | 0.620 |
| GARCH-t | 99% | 25 (16.3) | 1.53% | 0.044 | 0.398 |
| GARCH-normal | 95% | 82 (81.5) | 5.03% | 0.950 | 0.540 |
| GARCH-t | 95% | 87 (81.5) | 5.34% | 0.532 | 0.391 |

- GARCH removes the evidence of breach clustering (independence is not rejected at either level) and is well calibrated at 95%.
- The trade-off is that at 99% it produces too many breaches (1.5% to 1.9% against 1%), where the static methods had the right number. A likely contributor is that the static VaR was estimated on a window containing March 2020, so it sits high in calmer periods (see limitations).

![GARCH vs rolling volatility](figures/05_garch_vs_rolling_volatility.png)
![GARCH vs static breaches, 99%](figures/06_garch_vs_static_breaches_99.png)

### 5. 2008 stress test (1 September 2008 to 9 March 2009, 128 days)

**Scenario replay:** the portfolio fell **32.53%** over the window (maximum drawdown 32.59%, trough 5 March 2009). Equities, REITs, commodities and credit lost; TLT (+12.6%) and GLD (+16.5%) offset only a small part. The largest contributions to the loss came from SPY (-9.1 pts), EFA (-4.7), JPM (-4.1) and AAPL (-3.9).

![Crisis cumulative return](figures/09_crisis_cumulative_return.png)

**Pre-crisis risk (250 days to 29 August 2008) against stressed risk (inside the window):**

| Method | Calm 99% VaR | Stressed 99% VaR | Multiple | Calm 99% ES | Stressed 99% ES |
|---|---|---|---|---|---|
| Historical | 2.00% | 6.51% | 3.3x | 2.15% | 7.05% |
| Parametric | 2.11% | 6.78% | 3.2x | 2.42% | 7.74% |
| Student-t | 2.23% | 7.35% | 3.3x | 2.69% | 9.00% |
| Monte Carlo | 2.11% | 6.79% | 3.2x | 2.43% | 7.74% |

**Breaches during the crisis using the pre-crisis VaR:**

| Method | 99% breaches (expected 1.3) | 95% breaches (expected 6.4) |
|---|---|---|
| Historical | 34 (26.6%) | 41 (32.0%) |
| Parametric | 34 (26.6%) | 42 (32.8%) |
| Student-t | 34 (26.6%) | 42 (32.8%) |
| Monte Carlo | 34 (26.6%) | 42 (32.8%) |
| GARCH-normal | 6 (4.7%) | 12 (9.4%) |
| GARCH-t | 6 (4.7%) | 12 (9.4%) |

- The pre-crisis 250 days were fairly normal (Jarque-Bera p = 0.13), so all four static methods gave similar numbers and all failed in the same way: risk in the crisis was about 3 times what they implied.
- GARCH adapted much faster (6 breaches at 99% against 34), but still breached about four to five times more often than the 1.3 expected.
- Within the crisis, the Christoffersen test did not reject independence for the historical method (p = 0.15 at 99%, 0.08 at 95%).

![Crisis breaches, GARCH vs static, 99%](figures/12_crisis_garch_vs_static_99.png)

## Takeaways

- Normal-based VaR can pass a breach-count test and still understate tail severity: ES shows the problem more clearly than VaR does.
- A fat-tailed distribution (Student-t) fixes calibration at 95% but not breach clustering, because it is still a constant-volatility model.
- A time-varying volatility model (GARCH) fixes clustering and 95% calibration but over-breaches at 99% in this sample.
- Risk numbers calibrated in a calm window can be off by a factor of three in a crisis, which is why capital and margin for leveraged positions need to respond to volatility and be stress tested.

## Limitations

- **The backtest window overlaps the estimation window.** VaR is estimated on 2018 to 2022 and tested on January 2020 to June 2026, so roughly the first three years of the backtest are in-sample. The 2020 to 2022 volatility in the estimation window is also what makes the static methods look conservative at 95%.
- **The static and GARCH backtests are not like for like.** Static VaR is estimated once and held fixed, while GARCH is re-estimated every day on a rolling window.
- **Low power at 99%.** About 16 breaches are expected over 1,629 days, so the 99% tests can only detect large departures.
- **ES is checked informally** with the average realised return on breach days. No formal ES backtest is performed.
- **One portfolio, fixed weights, daily rebalancing, no costs or liquidity effects.** SPY overlaps with the four single stocks, so effective exposure to AAPL, JPM, XOM and CAT is slightly higher than the stated weights.
- **GARCH is fitted at portfolio level** with a zero mean and a 250-day window, which makes the parameter estimates noisy. Persistence and degrees of freedom over time are not reported.
- **One crisis, 128 days.** The 2008 results show how the methods behaved in a single episode, and the stress samples are small, particularly at 99%.
- **Data:** Yahoo Finance adjusted prices can be revised, so re-running the notebook later may change results slightly.

## How to run

Requires Python 3.12 or later.

```bash
git clone https://github.com/<your-username>/var-es-stress-test.git
cd var-es-stress-test
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab VaR_ES_Stress_Test.ipynb
```

Run the notebook top to bottom. It downloads data from Yahoo Finance on each run, so an internet connection is needed. The rolling GARCH fits take a few minutes.

## Repository structure

```
var-es-stress-test/
├── VaR_ES_Stress_Test.ipynb   # full analysis with saved outputs
├── figures/                   # charts exported from the notebook
├── requirements.txt
├── README.md
└── LICENSE
```

## Tech

Python, NumPy, pandas, SciPy, `arch`, `yfinance`, Matplotlib, Jupyter.

## Author

Luke Charlton, University of Bath (BSc Economics).
