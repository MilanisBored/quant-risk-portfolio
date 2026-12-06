# Quant Risk in 30 Days: Weekly Plan, Daily Tasks and GitHub Projects (Indian Markets)
 
Four weeks, one risk area per week, one shippable project per week. Every day ends with a commit, so the repo itself becomes the proof of work.
 
## Daily rhythm (about 2.5 to 3 hours)
 
| Slot | Weekdays | What to do |
|---|---|---|
| 6:30 to 7:15 | Theory | Textbook or paper, one concept only |
| 7:15 to 8:00 | Derive | Write the formula by hand, then summarise in your own words in `notes/` |
| 8:00 to 9:00 pm | Code | Implement that day's concept in Python |
| Lunch, 15 min | Recall | Anki cards, 5 to 10 new ones from today |
| Saturday | Deep study 3h, practice problems 3h | Hardest topic of the week, then timed questions |
| Sunday | Project day, 6 to 8h | Finish the weekly project, write the README, push, tag the release |
 
Rules that keep it working: one commit per day, never skip Sunday, and if a weekday is missed, the missed code moves to Saturday, not the project.
 
## GitHub setup (Day 0, 30 minutes)
 
1. Create the repo `quant-risk-portfolio` with a README, a `.gitignore` for Python and a `requirements.txt`.
2. Folders: `var-engine/`, `credit-scorecard/`, `bs-pricer/`, `backtesting/`, `notes/`, `data/`.
3. Work on a branch per week (`week-1-market-risk`), merge on Sunday through a pull request, then tag `v0.1-week1`, `v0.2-week2` and so on.
4. Open one GitHub Issue per project with a short definition of done, and close it when the Sunday PR merges.
5. Never commit raw datasets that are large or licensed. Commit a download script and a small sample instead.
6. Pin the repo on your profile and link it from LinkedIn after Week 1.
 
---
 
## Week 1: Market Risk
 
**Goal:** understand and harden the VaR engine you already have, so you can defend every number in an interview.
**Reading:** Hull chapters on risk measures and Greeks; BIS FRTB executive summary.
**Project:** `var-engine/` (NSE portfolio, three VaR methods, expected shortfall, stress, dashboard).
 
| Day | Learn | Build | Commit message |
|---|---|---|---|
| Mon | Log returns, volatility, skew, kurtosis, why fat tails matter | `notes/01_returns.ipynb`: Nifty return histogram, QQ plot, skew and kurtosis table | `docs: nifty return distribution analysis` |
| Tue | Historical simulation VaR and expected shortfall | Add window-sensitivity chart (250, 500, 1000 days) to the engine | `feat: historical VaR window sensitivity` |
| Wed | Parametric VaR, covariance matrix, Jarque-Bera | Add multi-asset covariance version, compare to weighted-return version | `feat: covariance-matrix parametric VaR` |
| Thu | Monte Carlo VaR, Ito correction, antithetic variates | Convergence plot of MC VaR vs number of simulations; add antithetic option | `feat: MC antithetic variates and convergence` |
| Fri | Greeks: delta, gamma, vega, theta | `greeks.py`: Black-Scholes Greeks for a Nifty option, delta-hedge example | `feat: black-scholes greeks module` |
| Sat | Stress testing, Basel market risk, FRTB basics | `stress_scenarios.py`: India crisis windows plus two hypothetical shocks | `feat: india stress scenarios` |
| Sun | Review | Run the full engine, update RBI repo rate, write project README with results and limitations, open PR, tag `v0.1-week1` | `release: week 1 var engine` |
 
**Definition of done:** the three VaR numbers are on one chart, you can explain in two sentences why they differ, the README states the data window and the limits of each method.
 
---
 
## Week 2: Credit Risk
 
**Goal:** build a probability-of-default model end to end and connect it to expected loss and capital.
**Reading:** Saunders and Allen on credit risk measurement; RBI's current capital adequacy circular for credit risk.
**Project:** `credit-scorecard/` (PD model, scorecard, expected loss, Merton comparison).
 
| Day | Learn | Build | Commit message |
|---|---|---|---|
| Mon | PD, LGD, EAD, expected vs unexpected loss | Choose dataset, write `data_prep.py`, document missing-value handling | `feat: credit data preparation` |
| Tue | Merton structural model, distance to default | `merton_model.py` for two NSE-listed firms using equity vol and debt from filings | `feat: merton distance to default` |
| Wed | Logistic regression for PD, train and test split | `pd_model.py` baseline with AUC | `feat: baseline logistic PD model` |
| Thu | Scorecard method: binning, weight of evidence, information value | Add WoE binning, Gini and KS statistics | `feat: woe binning and gini ks` |
| Fri | Rating migration matrices, counterparty risk, CVA overview | Markov chain migration example from a public transition matrix | `feat: rating migration markov chain` |
| Sat | Credit stress testing, capital approaches | `expected_loss.py`: EL = PD x LGD x EAD per borrower, portfolio EL under a PD shock | `feat: expected loss and pd stress` |
| Sun | Review | SHAP chart, README, PR, tag `v0.2-week2` | `release: week 2 credit scorecard` |
 
**Dataset note:** most open loan datasets are not Indian. Pick one, say so plainly in the README, and list what would change with RBI-regulated lender data.
**Regulatory note:** check which approach RBI currently allows for credit risk capital and which LGD and risk-weight figures actually apply before quoting any number. Do not copy figures from memory, including the ones in the earlier draft README.
 
**Definition of done:** AUC, Gini and KS reported on a held-out set, EL per borrower and for the portfolio, one paragraph on model limitations.
 
---
 
## Week 3: Quant Pricing
 
**Goal:** price Nifty options three ways and show that the methods agree.
**Reading:** Wilmott on stochastic calculus and Black-Scholes; Hull on options and volatility.
**Project:** `bs-pricer/` (analytic and MC pricer, implied volatility, Greeks surface).
 
| Day | Learn | Build | Commit message |
|---|---|---|---|
| Mon | Brownian motion, Ito's lemma, GBM | Simulate GBM paths, check the log-normal distribution of terminal prices | `feat: gbm path simulation` |
| Tue | Black-Scholes derivation and closed form | `black_scholes.py` for calls and puts, put-call parity test | `feat: black-scholes pricer with parity test` |
| Wed | Monte Carlo option pricing, variance reduction | `monte_carlo_pricer.py`, convergence to the analytic price with error bars | `feat: MC option pricer` |
| Thu | Implied volatility, smile and skew, India VIX | Newton or bisection IV solver, IV smile from a downloaded NSE option chain snapshot | `feat: implied vol solver and smile` |
| Fri | Interest rate models: Vasicek | Simulate short-rate paths, price a zero-coupon bond | `feat: vasicek simulation` |
| Sat | Path-dependent options: Asian and barrier | Price one Asian and one barrier option by MC | `feat: asian and barrier MC` |
| Sun | Review | 3D delta and gamma surface in Plotly, README, PR, tag `v0.3-week3` | `release: week 3 pricer` |
 
**Data note:** use NSE's downloadable F&O data files for option prices. Third-party scraping libraries break often, so keep a saved sample CSV in the repo.
 
**Definition of done:** analytic and MC prices agree within stated error, a plotted IV smile, a Greeks surface, and a test file with at least five unit tests.
 
---
 
## Week 4: Model Validation and the Reconciliation Case Study
 
**Goal:** validate your own Week 1 model the way an independent validator would, then write the piece nobody else has.
**Reading:** Federal Reserve SR 11-7; GARP FRM material on backtesting.
**Project:** `backtesting/` (Kupiec, Christoffersen, credit metrics, validation report, case study).
 
| Day | Learn | Build | Commit message |
|---|---|---|---|
| Mon | Model risk, SR 11-7 structure, model inventory | `notes/model_inventory.md` listing your three models, purpose, owner, limits | `docs: model inventory` |
| Tue | Backtesting VaR, exceptions, traffic light | `backtest_var.py`: exception count and zone on rolling Nifty data | `feat: var backtest and traffic light` |
| Wed | Kupiec and Christoffersen tests | Implement both likelihood-ratio tests with p-values | `feat: kupiec and christoffersen tests` |
| Thu | Credit model validation: Gini, KS, population stability index | `model_validation.py` on the Week 2 model | `feat: credit validation metrics` |
| Fri | Sensitivity analysis, challenger models | Perturb inputs, compare against a simple benchmark model | `feat: sensitivity and challenger comparison` |
| Sat | Writing a validation report | Draft `validation_report.md`: scope, data, tests, findings, rating, recommendations | `docs: model validation report draft` |
| Sun | Reconciliation to risk | Write `recon_risk_casestudy.md`: how a missed or late trade booking distorts positions and VaR, with a small numerical example, then PR and tag `v0.4-week4` | `release: week 4 validation and case study` |
 
**Definition of done:** a report a hiring manager can read in ten minutes, and a case study built on your own desk experience, with no confidential firm or client details.
 
---
 
## After day 30
 
- Rewrite the top-level README with one screenshot or chart per project and a one-line result for each.
- Convert your CV bullets from tasks to outcomes, for example "built a VaR engine comparing three methods on NSE data, backtested with Kupiec and Christoffersen tests".
- Apply to market risk, model validation and risk technology roles, and bring the case study to every interview.
- Book FRM Part 1 with a date, because a deadline keeps the study going.
 
## Weekly review (15 minutes every Sunday night)
 
What shipped, what slipped, what to cut next week. If two weeks in a row slip, shrink the project, not the theory.
 
