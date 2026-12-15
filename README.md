# Post-earnings-announcement-drift

When a company beats or misses Wall Street's expectations, does the stock price adjust right away, or does it keep "drifting" in the direction of the surprise for weeks? We test this for S&P 100 mega-caps with Fama-French 3-factor abnormal returns, and ask whether a **revenue** surprise (hard to manage through accounting) moves prices differently from an **EPS** surprise.

Team: Giel Schroeder, Kip Stackle, Will Badulescu (ECON S5560, Cal Poly).

## Pilot (current)
5 firms (AAPL, JPM, WMT, XOM, JNJ) × 4 quarters, announcements Oct 2025 – Aug 2026.

- `pead-data-clean.qmd`: the whole pipeline: factors, prices, abnormal returns, CAR[0,1] and CAR[2,30], surprises and regimes, summary tables, regressions, figure.
- `data/raw/`: Fama-French daily factors, cached prices, and `pilot_earnings.csv` (EPS and revenue, actual vs. consensus, with sources).
- `output/`: `fig1_car_by_eps_surprise.png`, `fig2_car_by_regime.png` and `pilot_events.csv` (one row per event).
- `DECISIONS.md`: every data and method choice, with the reason.

## Run it
Open `Post-earnings-announcement-drift.Rproj` in RStudio and click **Render** on `pead-data-clean.qmd` (packages: tidyverse, here, frenchdata, tidyquant, fixest, knitr).
