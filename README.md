# Portfolio Risk: VaR, Stress Tests and Backtesting

### How much can a EUR 1M European portfolio lose, on a normal day and in a crisis? And can the VaR model be trusted?

Value at Risk (VaR) is the standard measure of market risk, but it can fail when markets fall. This project computes it with three methods, replays past crises, then checks whether the VaR would have worked.

**Short answer:** on 99% of days, the loss stays below about EUR 32,000. In a crisis like 2008 or Covid, it would be around EUR 300,000. The VaR is also exceeded more often than promised, so it should not be used alone.

- **Portfolio (20% each):** LVMH (MC), TotalEnergies (TTE), BNP Paribas (BNP), Sanofi (SAN) and a euro government bond ETF (iShares 7-10yr, IBGM).
- **Data:** daily prices from January 2008 to November 2026 (Yahoo Finance).
- **Full analysis:** [portfolio_var.ipynb](portfolio_var.ipynb)

## Key results

| 1-day risk (EUR, rounded) | Historical | Parametric | Monte Carlo |
|:---|---:|---:|---:|
| VaR 95% | 17,600 | 18,700 | 18,600 |
| VaR 99% | 31,800 | 26,600 | 26,500 |
| Expected Shortfall 97.5% | 33,700 | 26,700 | 26,600 |

These figures use the whole period (2008-2026). On 99% of days, the portfolio loses less than about EUR 32,000. Expected Shortfall is the average loss on the worst 2.5% of days.

| Stress scenario | Loss (EUR, rounded) |
|:---|---:|
| 2008 crisis (Sept. 2008 to March 2009) | 272,400 |
| Covid crash (19 Feb. to 18 March 2020) | 317,400 |
| Interest rates +200 bp (bond ETF only) | 26,400 |

A crisis like Covid would cost about 32% of the portfolio in one month. VaR alone does not show this, because it describes ordinary days.

| Backtest of the 99% VaR (4,543 days) | Exceptions | Expected | Kupiec test |
|:---|---:|---:|:---|
| Historical VaR | 65 | 45 | Rejected (p = 0.006) |
| Parametric VaR | 79 | 45 | Rejected (p < 0.001) |

An exception is a day when the loss is larger than the VaR. There are too many to be explained by chance: both models underestimate the risk.

## Main findings

### 1. One stock accounts for a third of the risk

Each asset is 20% of the capital, but not 20% of the risk. BNP Paribas alone brings about 35% of it, while the bond ETF adds almost none.

### 2. The normal distribution underestimates extreme losses

At 95%, the three methods give similar results. At 99%, the historical VaR is about 20% higher than the two others, which both assume normal returns.

Real returns have fatter tails: the worst day (-9.4%, in March 2020) is about 8 standard deviations from the mean, which is almost impossible under a normal distribution.

![Historical returns compared with a normal distribution](outputs/historical_vs_normal.png)

### 3. Diversification depends on the type of shock

In 2008, the bond ETF gained 8% and softened the loss. During Covid, it fell by 6% and no longer offset the losses on stocks. An asset that diversifies on average does not protect in every crisis.

![Loss by asset in the 2008 and Covid scenarios](outputs/stress_contributions.png)

### 4. The VaR reacts too slowly to crises

Each day, the VaR is computed on the last 250 days. When a crisis starts, these days are still calm, so the VaR is too low: 9 exceptions in 2011 and 8 in 2020, against 2 to 3 expected per year. It then stays too high until the crisis days leave the window.

![Backtest of the 99% historical VaR](outputs/var_backtest.png)

The window length matters too. With 250 days, the 99% VaR depends on the 3 or 4 worst days only, so it is imprecise. With 500 days, the historical VaR passes the Kupiec test (50 exceptions for 43 expected, p = 0.29), but 11 of them fall in 2020: a longer window is more accurate, but even slower.

## Method

1. **Portfolio:** daily returns and share of the total risk brought by each asset.
2. **VaR and Expected Shortfall:** historical, parametric and Monte Carlo (100,000 simulated days).
3. **10-day VaR:** square-root-of-time rule compared with actual 10-day returns. Both give about EUR 100,000 at 99%.
4. **Stress tests:** 2008, Covid, and a +200 bp rate shock with duration and convexity, checked against the 2022 rate rise.
5. **Backtesting:** rolling 250-day VaR and Kupiec test.

## Limitations and next steps

- Constant weights (daily rebalancing) and no transaction costs.
- Only five assets, and all four stocks are French.
- The convexity of the bond ETF (60) is an assumption.
- The Kupiec test counts exceptions but ignores whether they are clustered.
- Next step: keep a long window, but scale past returns to today's volatility, so that the VaR is both accurate and fast.

## Run the project

```bash
pip install -r requirements.txt
```

Then open `portfolio_var.ipynb` and run all cells. The charts are saved in `outputs/`.

## References

- Kupiec, P. (1995), [*Techniques for Verifying the Accuracy of Risk Measurement Models*](https://econpapers.repec.org/RePEc:fip:fedgfe:95-24), Federal Reserve Board: the backtest used here.
- Basel Committee (2019), [*Minimum Capital Requirements for Market Risk*](https://www.bis.org/publications/201901-standards-minimum-capital-requirements-market-risk): the 97.5% level of the Expected Shortfall.
- BlackRock, [iShares Euro Government Bond 7-10yr ETF](https://www.blackrock.com/uk/individual/products/251738/ishares-euro-government-bond-710yr-ucits-etf), August 2026 factsheet: the duration of the ETF (7.21).

## Development notes

This is a learning project: I wanted to go beyond the theory of my courses and test it on real market data.

- **From theory to practice:** I knew the VaR formula, duration and hypothesis testing from my courses (portfolio theory, fixed income, econometrics). Here I applied them to a full portfolio, and saw where they work and where they fail.
- **New topics:** I discovered how to run stress tests and backtest a VaR model, and learned the Kupiec test for this project.
- **Python:** I learned to download, clean and analyse market data with pandas and NumPy, and to turn a notebook into a complete project.
- **Working with an AI assistant:** Claude (Anthropic) explained concepts, wrote and corrected part of the code with me, and helped with the English texts. I learned to ask precise questions and to check the answers instead of accepting them.

## Author

**Loris Abeille**, Master 1 in Finance, Université Paris Dauphine - PSL · [LinkedIn](https://linkedin.com/in/loris-abeille)
