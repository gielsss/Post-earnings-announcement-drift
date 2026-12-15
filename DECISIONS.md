# Decision log

Every data and method choice in the pilot, with the reason. Newest last.

| Date | Decision | Why |
|---|---|---|
| 2026-11-18 | Pilot = 5 firms × 4 quarters before the full S&P 100 × 12 quarters study. | Scope the pipeline cheaply first (recommended by Prof. Doremus, Dec 9). |
| 2026-12-14 | Swapped BRK-B for JNJ in the pilot. | Berkshire has almost no analyst EPS consensus (none on Nasdaq's surprise table), so it can't be sorted into a surprise regime. JNJ keeps the pilot spread across sectors (tech, banks, retail, energy, health care). |
| 2026-12-14 | Pilot announcements are those made Oct 2025 – Aug 2026, not the most recent four. | Ken French's daily factors currently end Oct 30, 2026. The drift window needs 30 trading days after day 0, so later announcements can't be measured yet. The code keeps only events with 30 trading days of factor data after day 0 and a full estimation window, and stops if the pilot isn't 20 events. |
| 2026-12-14 | Event day 0 = first trading day on or after the announcement if before market open; first trading day strictly after it if after market close (handles weekends and holidays). | Day 0 should be the first day the market can trade on the news. |
| 2026-12-14 | Abnormal return = excess return − (β_mkt·Mkt-RF + β_smb·SMB + β_hml·HML); the estimated alpha is left out. | Alphas estimated over 131 days are noisy and would add a spurious trend to a 30-day CAR. |
| 2026-12-14 | Prices: Yahoo Finance adjusted close via `tidyquant`, cached in `data/raw/pilot_prices.rds`. | Free, includes dividends and splits; caching keeps every run identical. |
| 2026-12-14 | Surprise = (actual − consensus) / abs(consensus), for EPS and revenue. Beat = surprise > 0; exactly meeting counts as not beating. | Matches the proposal; the zero rule makes regimes well defined. |
| 2026-12-14 | Pilot regressions use HC1 robust SEs instead of clustering by quarter, and Model 4 (controls + fixed effects) is skipped. | 4 quarters = 4 clusters, too few for clustered SEs; 20 events can't support fixed effects. Both return in the full study. |
| 2026-12-14 | Earnings data: EPS from Nasdaq's earnings-surprise table; revenue consensus and missing quarters collected from public earnings coverage, with a source on every row of `data/raw/pilot_earnings.csv`. | No free API gives historical revenue consensus. Hand-collection is fine for 20 events but not for 1,200; the full study needs a data source (see the proposal). |
| 2026-12-14 | Consensus provider for every row: Zacks (EPS and revenue). Other providers' figures are kept in the `notes` column. | One provider keeps the surprises comparable. Zacks matched Nasdaq's EPS consensus in 15 of 16 checks; the exception (JPM Q4 2025: 4.87 Nasdaq vs 5.01 Zacks/LSEG) uses Nasdaq's 4.87. |
| 2026-12-14 | JPM Q2 2026 revenue: removed the ~$4.6B one-time Visa-stake gain (57,350 → 52,750). JPM revenue is net revenue as reported, not managed basis. | The consensus and the adjusted EPS both exclude the gain; keeping it would turn an accounting item into a 17% "surprise". |
| 2026-12-14 | Figure 1 splits events at the median EPS surprise; the regime chart is Figure 2, with confidence bands only for groups of 5+. | 17 of 20 pilot events are double beats, so regimes barely vary; a 2-event group has a t critical value of 12.7 and its band hides everything else. |
