# demo walkthrough

Read-aloud script plus copy-paste commands for showcasing the forecasting toolkit. Use this when recording a demo or running a live session.

---

## quick links
- [why this demo matters](#why-this-demo-matters)
- [what we’ll cover](#what-well-cover)
- [algorithm cheat sheet](#algorithm-cheat-sheet)
- [conventions](#conventions)
- [0 setup](#0-setup)
- [1 flat baseline](#1-flat-baseline)
- [2 predictable growth](#2-predictable-growth)
- [3 flat with spikes ≤10](#3-flat-with-spikes-leq10)
- [4 flat with spikes ≤20](#4-flat-with-spikes-leq20)
- [5 growth with spikes ≤10](#5-growth-with-spikes-leq10)
- [6 growth with spikes ≤20](#6-growth-with-spikes-leq20)
- [closing notes](#closing-notes)

---

## why this demo matters
In FinOps, clear and transparent forecasts are critical for budget planning and risk detection. This walkthrough uses synthetic, deterministic datasets to show how each algorithm behaves under flat costs, steady growth, and spiky outliers.

## what we’ll cover
We generate multiple datasets, run a range of forecasting approaches, and compare outputs across short-, medium-, and long-horizon windows. The demo emphasizes intuition: when does a method stay calm, react quickly, or overfit?

## algorithm cheat sheet
- **SMA** simple moving average; very stable, slow to react.
- **ES** exponential smoothing; weighted toward recent data.
- **Holt-Winters** triple exponential smoothing; tracks level + trend (+ seasonality if present).
- **ARIMA** statistical model capturing autocorrelation.
- **SARIMA** seasonal ARIMA; adds periodic patterns.
- **Theta** blended level/trend baseline.
- **Prophet** piecewise linear trend with changepoints and seasonality priors.
- **NeuralProphet** neural network variant requiring sufficient variation.
- **Ensemble** average of all available methods to reduce variance.
- Optional **Darts** algorithms; enable on demand.

## conventions
- inputs under `demo/input/`
- outputs (forecasts and plots) under `demo/out/`
- date column `PeriodStart`, value column `Cost`
- commands are copy-paste ready; narration text precedes each block

## 0 setup
```bash
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p demo/input demo/out
```
Narration: “I’m activating the environment, installing requirements, and preparing input/output folders.”

Key tools: `generate_series.py`, `forecast_costs.py`, `plot_forecasts.py`.

Important flags: `--date-column`, `--value-column`, `--sma-window`, `--es-alpha`, `--hw-*`, `--prophet-weekly-seasonality`, `--ensemble`.

Enable optional models with `--neural-prophet` and `--darts-algorithm <algo>` (theta, exponential_smoothing, arima, auto_arima, linear_regression, random_forest, xgboost). Missing libraries emit tagged warnings like `[darts-missing]` or `[neuralprophet-missing]`. Constant series trigger `[neuralprophet-constant]` fallback.

Tip: combine `--neural-prophet --darts-algorithm theta` to showcase both optional paths.

---

## 1 flat baseline
Narration: “Let’s start with a perfectly flat year and see how models behave.”
```bash
python demo/generate_series.py \
  --pattern flat --granularity daily --periods 365 \
  --baseline 10 --noise 0.0 \
  --out demo/input/daily_flat.csv

python forecast.py \
  --input demo/input/daily_flat.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_flat_forecasts.csv --output demo/out/daily_flat_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_forecasts.csv --output demo/out/daily_flat_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_forecasts.csv --output demo/out/daily_flat_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_flat_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat • Next Month" \
  --output demo/out/daily_flat_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_flat_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat • Next Quarter" \
  --output demo/out/daily_flat_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_flat_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat • Next Year" \
  --output demo/out/daily_flat_next_year.png
```
Talking point: “SMA stays exactly flat; ES and Holt-Winters align; ensemble mirrors the shared behavior.”

---

## 2 predictable growth
Narration: “Next, a steady upward trend at half a unit per day.”
```bash
python demo/generate_series.py \
  --pattern upward_trend --granularity daily --periods 365 \
  --baseline 10 --trend 0.5 --noise 0.0 \
  --out demo/input/daily_growth.csv

python forecast.py --input demo/input/daily_growth.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_growth_forecasts.csv --output demo/out/daily_growth_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_forecasts.csv --output demo/out/daily_growth_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_forecasts.csv --output demo/out/daily_growth_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_growth_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth • Next Month" \
  --output demo/out/daily_growth_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_growth_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth • Next Quarter" \
  --output demo/out/daily_growth_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_growth_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth • Next Year" \
  --output demo/out/daily_growth_next_year.png
```
Talking point: “Holt-Winters captures the slope; Prophet adapts with changepoints; the ensemble balances slower and faster reactions.”

---

## 3 flat with spikes ≤10
Narration: “Introduce bounded volatility—occasional spikes up to ten percent.”
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat_10_base.csv

python demo/add_spikes.py --input demo/input/daily_flat_10_base.csv \
  --output demo/input/daily_flat_spikes_10.csv --max-pct 0.10 --prob 0.05

python forecast.py --input demo/input/daily_flat_spikes_10.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_spikes_10_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_10_forecasts.csv --output demo/out/daily_flat_spikes_10_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_10_forecasts.csv --output demo/out/daily_flat_spikes_10_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_10_forecasts.csv --output demo/out/daily_flat_spikes_10_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_10_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤10% • Next Month" \
  --output demo/out/daily_flat_spikes_10_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_10_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤10% • Next Quarter" \
  --output demo/out/daily_flat_spikes_10_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_10_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤10% • Next Year" \
  --output demo/out/daily_flat_spikes_10_next_year.png
```
Talking point: “Watch how quickly each method recovers post-spike—ES and Prophet respond faster; SMA lags.”

---

## 4 flat with spikes ≤20
Narration: “Same baseline, but spikes are twice as large.”
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat_20_base.csv

python demo/add_spikes.py --input demo/input/daily_flat_20_base.csv \
  --output demo/input/daily_flat_spikes_20.csv --max-pct 0.20 --prob 0.05

python forecast.py --input demo/input/daily_flat_spikes_20.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_spikes_20_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_20_forecasts.csv --output demo/out/daily_flat_spikes_20_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_20_forecasts.csv --output demo/out/daily_flat_spikes_20_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_flat_spikes_20_forecasts.csv --output demo/out/daily_flat_spikes_20_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_20_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤20% • Next Month" \
  --output demo/out/daily_flat_spikes_20_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_20_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤20% • Next Quarter" \
  --output demo/out/daily_flat_spikes_20_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_flat_spikes_20_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Flat+Spikes≤20% • Next Year" \
  --output demo/out/daily_flat_spikes_20_next_year.png
```
Talking point: “Higher volatility shows where ensemble smoothing helps temper oscillations.”

---

## 5 growth with spikes ≤10
Narration: “Combine growth trend with moderate spikes—common FinOps scenario.”
```bash
python demo/generate_series.py --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 --out demo/input/daily_growth_10_base.csv

python demo/add_spikes.py --input demo/input/daily_growth_10_base.csv \
  --output demo/input/daily_growth_spikes_10.csv --max-pct 0.10 --prob 0.05

python forecast.py --input demo/input/daily_growth_spikes_10.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_spikes_10_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_10_forecasts.csv --output demo/out/daily_growth_spikes_10_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_10_forecasts.csv --output demo/out/daily_growth_spikes_10_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_10_forecasts.csv --output demo/out/daily_growth_spikes_10_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_10_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤10% • Next Month" \
  --output demo/out/daily_growth_spikes_10_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_10_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤10% • Next Quarter" \
  --output demo/out/daily_growth_spikes_10_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_10_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤10% • Next Year" \
  --output demo/out/daily_growth_spikes_10_next_year.png
```
Talking point: “Observe how trend-aware methods recover versus purely reactive ones.”

---

## 6 growth with spikes ≤20
Narration: “Stress test with large spikes on a rising baseline.”
```bash
python demo/generate_series.py --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 --out demo/input/daily_growth_20_base.csv

python demo/add_spikes.py --input demo/input/daily_growth_20_base.csv \
  --output demo/input/daily_growth_spikes_20.csv --max-pct 0.20 --prob 0.05

python forecast.py --input demo/input/daily_growth_spikes_20.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_spikes_20_forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_20_forecasts.csv --output demo/out/daily_growth_spikes_20_next_month.csv --days 30
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_20_forecasts.csv --output demo/out/daily_growth_spikes_20_next_quarter.csv --days 90
python demo/filter_forecast_horizon.py --input demo/out/daily_growth_spikes_20_forecasts.csv --output demo/out/daily_growth_spikes_20_next_year.csv --days 365

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_20_next_month.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤20% • Next Month" \
  --output demo/out/daily_growth_spikes_20_next_month.png

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_20_next_quarter.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤20% • Next Quarter" \
  --output demo/out/daily_growth_spikes_20_next_quarter.png

python demo/plot_forecasts.py --input demo/out/daily_growth_spikes_20_next_year.csv \
  --date-column PeriodStart --value-column Cost \
  --algos sma es hw prophet ensemble \
  --title "Growth+Spikes≤20% • Next Year" \
  --output demo/out/daily_growth_spikes_20_next_year.png
```
Talking point: “Highlight both the resilience and limits of each model under extreme volatility.”

---

## closing notes
- SMA is stable, ES responds faster, Holt-Winters captures trend, Prophet adapts via changepoints.
- Ensemble averages reduce variance and provide a dependable baseline.
- Short horizons emphasize recent dynamics; longer horizons expose drift—key for budget planning.

> Continue with [demo scenarios](./demo-scenarios) for step-by-step reproduction or [demo tools](./demo-tools) for deeper tool references.
