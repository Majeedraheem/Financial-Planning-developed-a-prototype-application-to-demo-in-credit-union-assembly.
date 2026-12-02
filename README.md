# Financial Planning Prototype | Savings and Monte Carlo in Python

I built a Python notebook that values a sample savings portfolio and explores how a stock-and-bond portfolio might behave under different simulation horizons.

## What I built

- **Savings check.** Used market-data APIs to value sample crypto and ETF holdings and compare the result with an emergency-fund target.
- **Scenario analysis.** Used historical ETF prices and a Monte Carlo helper to visualize variability across 500 simulated paths at each horizon. The notebook uses 252 trading days per year and explores 5, 10, and 30 years.

## Saved simulation charts

### Five-year paths

![Five-year Monte Carlo simulation paths](Starter_Code/MC_fiveyear_sim_plot.png)

### Ten-year paths

![Ten-year Monte Carlo simulation paths](Starter_Code/MC_Ten_year_sim_plot.png)

### Thirty-year paths

![Thirty-year Monte Carlo simulation paths](Starter_Code/MC_thiertyear_sim_plot.png)

## How I checked it

I reviewed the notebook’s configured simulation horizons and checked the saved plots. The ten-year section calls the five-year simulation object for its distribution plot, so the README uses the ten-year path chart and omits that distribution. The API-dependent workflow requires a fresh run to reproduce results with a new data snapshot.

[Notebook](Starter_Code/financial-planner.ipynb) · [Monte Carlo helper](Starter_Code/MCForecastTools.py)

## What it supports

The prototype demonstrates how savings assumptions and time horizons shape scenario comparisons. The charts reflect the notebook inputs and simulation assumptions.
