# forecasting tool

`forecast.py` provides a unified interface for multiple forecasting algorithms, from simple moving averages to neural network models. It is purpose-built for FinOps workloads but applies to any time series data that fits the toolkit standards.

> **Related content:** review [coding standards](../foundation/coding-standards) for implementation details, [command architecture](../architecture/command-architecture) for composition patterns, and the [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo) to see end-to-end workflows.

---

## quick links
- [overview](#overview)
- [quick start](#quick-start)
- [pipe-first workflows](#pipe-first-workflows-stdinstdout)
- [input requirements](#input-requirements)
- [core algorithms](#core-algorithms)
- [command line options](#command-line-options)
- [installation](#installation)
- [usage examples](#usage-examples)
- [output format](#output-format)
- [error handling](#error-handling)
- [best practices](#best-practices)
- [troubleshooting](#troubleshooting)
- [integration](#integration)
- [see also](#see-also)

---

## overview
The forecasting tool orchestrates multiple time series models behind a single CLI. It consumes CSV data via stdin or files, emits CSV forecasts, and follows the toolkit’s streaming conventions.

## quick start
```bash
# ensemble baseline
python forecast.py \
  --input data.csv \
  --date-column PeriodStart \
  --value-column Cost \
  --ensemble > forecasts.csv

# enable optional models
python forecast.py \
  --input data.csv \
  --date-column PeriodStart \
  --value-column Cost \
  --neural-prophet \
  --darts-algorithm theta \
  --ensemble > forecasts.csv
```

> **🎯 Try it interactively**: Use the [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo) to experiment with forecasting algorithms using your own data or explore built-in scenarios.

## pipe-first workflows (stdin/stdout)
All demo tools are pipe-friendly, enabling chained workflows without temp files.

### daily flat + toys seasonality → forecast
```bash
python tools/generate_series.py \
  --pattern flat --granularity daily --periods 365 --baseline 100 --noise 0.0 \
| python tools/add_seasonality.py --preset toys \
| python forecast.py --date-column PeriodStart --value-column Cost --ensemble \
> forecasts_flat_toys.csv
```

### daily growth + holidays seasonality → forecast
```bash
python tools/generate_series.py \
  --pattern upward_trend --granularity daily --periods 365 --baseline 100 --trend 0.5 --noise 0.0 \
| python tools/add_seasonality.py --preset holidays \
| python forecast.py --date-column PeriodStart --value-column Cost --ensemble \
> forecasts_growth_holidays.csv
```

### add spikes inline (random)
```bash
python tools/generate_series.py \
  --pattern flat --granularity daily --periods 365 --baseline 10 --noise 0.0 \
| python tools/add_spikes.py --max-pct 0.10 --prob 0.05 \
| python forecast.py --date-column PeriodStart --value-column Cost --ensemble \
> forecasts_flat_spikes_10.csv
```

### fixed-duration marketing bump → forecast
```bash
python tools/generate_series.py \
  --pattern flat --granularity daily --periods 365 --baseline 100 --noise 0.0 \
| python tools/add_spike.py \
  --start-date 2025-05-01 --length 4 --pct 0.5 \
| python forecast.py --date-column PeriodStart --value-column Cost --ensemble \
> forecasts_flat_marketing_bump.csv
```

### fixed-duration outage / savings deep → forecast
```bash
python tools/generate_series.py \
  --pattern flat --granularity daily --periods 365 --baseline 100 --noise 0.0 \
| python tools/add_deep.py \
  --start-date 2025-05-01 --length 3 --pct 0.3 \
| python forecast.py --date-column PeriodStart --value-column Cost --ensemble \
> forecasts_flat_outage_deep.csv
```

> **Note:** omit `--input/--output/--out` to rely on stdin/stdout. Commands such as `aws/cost_and_usage.py` and `aws/budget_analysis.py` already honor the streaming pattern.

## input requirements
- CSV input with explicit date and value columns.
- date column must be parseable by pandas (ISO format recommended).
- value column must be numeric with no missing entries.
- ensure consistent frequency (daily/monthly) before forecasting.

## core algorithms
### built-in methods
| method | description | best for |
| --- | --- | --- |
| `sma` | simple moving average | steady baselines |
| `es` | exponential smoothing | fast reaction to recent changes |
| `holt-winters` | triple exponential smoothing | trend and seasonality |
| `arima` | autoregressive integrated moving average | short-term autocorrelation |
| `sarima` | seasonal arima | pronounced seasonal behavior |
| `theta` | theta method | strong baseline on simple series |
| `prophet` | facebook prophet | trend shifts + seasonality |
| `ensemble` | average of available models | variance reduction |

### optional methods
| method | flag | requirements | description |
| --- | --- | --- | --- |
| `neural_prophet` | `--neural-prophet` | `pip install neuralprophet` | neural variant of prophet |
| `darts` | `--darts-algorithm <algo>` | `pip install u8darts` | additional algorithms (theta, arima, etc.) |

## command line options
### required
- `--input` path to CSV input (omit to read stdin).
- `--date-column` name of the date column.
- `--value-column` numeric column to forecast.

### model selection
- `--ensemble` include ensemble average (recommended).
- `--neural-prophet` enable NeuralProphet column.
- `--darts-algorithm <algo>` compute Darts forecast with selected algorithm.

### algorithm tuning
- `--sma-window N` window size for SMA (default 7).
- `--es-alpha FLOAT` smoothing (0–1, default 0.3).
- `--hw-alpha FLOAT`, `--hw-beta FLOAT`, `--hw-gamma FLOAT` tuning for Holt-Winters.
- `--prophet-weekly-seasonality`, `--prophet-daily-seasonality` boolean toggles.
- `--arima-order "p,d,q"` manual ARIMA order.
- `--sarima-order "p,d,q,P,D,Q,s"` manual SARIMA order.

### output
- `--output` path for CSV output (defaults to stdout).
- `--forecast-periods N` horizon length (default 30).

## installation
### core dependencies
```bash
pip install pandas numpy prophet matplotlib
```

### optional dependencies
```bash
# ARIMA/SARIMA support
pip install statsmodels pmdarima

# Darts algorithms
pip install u8darts

# NeuralProphet
pip install neuralprophet
```

## usage examples
### basic forecasting
```bash
python forecast.py \
  --input monthly_costs.csv \
  --date-column Date \
  --value-column Amount \
  --ensemble
```

### advanced configuration
```bash
python forecast.py \
  --input daily_usage.csv \
  --date-column PeriodStart \
  --value-column Cost \
  --sma-window 14 \
  --es-alpha 0.2 \
  --hw-alpha 0.4 \
  --hw-beta 0.2 \
  --prophet-weekly-seasonality true \
  --neural-prophet \
  --darts-algorithm auto_arima \
  --ensemble \
  --forecast-periods 90
```

### darts algorithm choices
- `exponential_smoothing`
- `arima`
- `auto_arima`
- `theta`
- `linear_regression`
- `random_forest`
- `xgboost`

## output format
- output CSV repeats the original date and value columns.
- adds one column per forecasting method.
- forecast horizon appended for the specified number of periods.

**column naming**
- `sma`, `es`, `hw`, `arima`, `sarima`, `theta`, `prophet`, `neural_prophet`, `darts`, `ensemble`.

## error handling
### missing dependencies
- tagged warnings, e.g. `[neuralprophet-missing]`.
- missing methods output `NaN` while run continues.

### model failures
- constant series fallback for NeuralProphet.
- insufficient history yields `NaN` in corresponding columns.
- failures produce descriptive error messages with guidance.

## best practices
### data preparation
1. clean anomalies and fill missing values.
2. ensure regular frequency.
3. provide 30–50 historical points for stability.

### model selection
1. start with `--ensemble` baseline.
2. enable NeuralProphet or Darts when extra nuance is required.
3. compare methods on historical backtests.

### parameter tuning
1. adjust `--sma-window` for responsiveness vs. stability.
2. elevate `--es-alpha` to prioritize recent data.
3. tune Holt-Winters smoothing for pronounced trend/seasonality.

## troubleshooting
### empty columns
- check optional libraries are installed.
- review stderr for tagged warnings.
- confirm data variance is sufficient.

### degraded forecast quality
- try alternative algorithms.
- revisit smoothing parameters.
- validate data quality (outliers, gaps).

### memory pressure
- decrease `--forecast-periods`.
- disable heavy models.
- sample data before forecasting.

### debug mode
Use `--verbose` to surface detailed training logs and parameter selection.

## integration
### toolkit commands
- chain with `generate_series.py`, `add_spikes.py`, `filter_forecast_horizon.py`, and `plot_forecasts.py`.

### programmatic usage
```python
from forecast import forecast_time_series

result = forecast_time_series(
    df=your_dataframe,
    date_col="Date",
    value_col="Value",
    methods=["sma", "es", "ensemble"],
    forecast_periods=30,
)
```

## see also
- [coding standards](../foundation/coding-standards)
- [command architecture](../architecture/command-architecture)
- [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo)
