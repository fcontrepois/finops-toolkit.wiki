# demo tools

Utilities for generating synthetic datasets, manipulating forecasts, and plotting results. These helper scripts support the [demo scenarios](./demo-scenarios) and can be complemented with the interactive [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo) for interactive exploration.

---

## quick links
- [tool overview](#tool-overview)
- [generate_series.py](#generate_seriespy)
- [add_spikes.py](#add_spikespy)
- [filter_forecast_horizon.py](#filter_forecast_horizonpy)
- [plot_forecasts.py](#plot_forecastspy)
- [workflow examples](#workflow-examples)
- [tips and best practices](#tips-and-best-practices)

---

## tool overview
| tool | purpose | input | output |
| --- | --- | --- | --- |
| `generate_series.py` | synthetic time series generator | CLI parameters | CSV with dates/values |
| `add_spikes.py` | inject random bounded spikes | CSV | spiked CSV |
| `filter_forecast_horizon.py` | extract time-limited forecasts | CSV | trimmed CSV |
| `plot_forecasts.py` | visualize actuals vs forecasts | CSV | PNG plot |

---

## generate_series.py
Create deterministic CSV datasets for demos and tests.

### usage
```bash
python demo/generate_series.py [OPTIONS] --out OUTPUT.csv
```

### required
- `--pattern` (flat, upward_trend, downward_trend, seasonal, step_change, spike)
- `--granularity` (daily, monthly)
- `--out` path to write CSV

### key parameters
- `--periods` number of rows (default 36)
- `--baseline` base value (default 100)
- `--noise` multiplicative noise 0–1 (default 0.05)
- `--trend` per-period delta
- `--season-length` and `--amplitude`
- `--step-index`/`--step-size` for `step_change`
- `--spike-index`/`--spike-size` for `spike`
- `--date-column`, `--value-column`
- `--start`, `--end-date`

### examples
```bash
# flat, no noise
a python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat.csv

# seasonal growth
python demo/generate_series.py --pattern seasonal --granularity monthly --periods 36 \
  --baseline 1000 --trend 10 --season-length 12 --amplitude 200 --noise 0.1 \
  --out demo/input/monthly_seasonal.csv
```

> deterministic randomness ensures reproducibility; values are clamped non-negative.

---

## add_spikes.py
Add positive spikes bounded by probability and magnitude.

### usage
```bash
python demo/add_spikes.py --input INPUT.csv --output OUTPUT.csv [OPTIONS]
```

### parameters
- `--max-pct` maximum spike percentage (default 0.10)
- `--prob` daily chance of spike (default 0.05)
- `--seed` deterministic seed (default 42)
- `--date-column`, `--value-column`

### examples
```bash
python demo/add_spikes.py --input demo/input/daily_flat.csv \
  --output demo/input/daily_flat_spikes.csv \
  --max-pct 0.10 --prob 0.05

python demo/add_spikes.py --input demo/input/daily_growth.csv \
  --output demo/input/daily_growth_spikes.csv \
  --max-pct 0.20 --prob 0.10
```

### algorithm
1. generate random number per data point.
2. if lower than probability threshold, apply spike.
3. spike multiplier is random between `1.0` and `1.0 + max_pct`.

---

## filter_forecast_horizon.py
Slice forecast results to a defined horizon.

### usage
```bash
python demo/filter_forecast_horizon.py --input INPUT.csv --output OUTPUT.csv --days N
```

### parameters
- `--days` length of horizon (30, 90, 365, etc.)
- `--date-column`, `--value-column`

### examples
```bash
python demo/filter_forecast_horizon.py --input demo/out/forecasts.csv \
  --output demo/out/next_month.csv --days 30

python demo/filter_forecast_horizon.py --input demo/out/forecasts.csv \
  --output demo/out/next_year.csv --days 365
```

### algorithm
1. detect first forecasted period.
2. filter dataset to `[start, start + days)`.
3. preserve all forecast columns.

---

## plot_forecasts.py
Render plots comparing actual data to forecasts.

### usage
```bash
python demo/plot_forecasts.py --input INPUT.csv --output PLOT.png [OPTIONS]
```

### parameters
- `--date-column`, `--value-column`
- `--algos` comma-separated list of forecast columns
- `--title`
- `--figsize WIDTH,HEIGHT`
- `--dpi`

### algorithm choices
`sma`, `es`, `hw`, `arima`, `sarima`, `theta`, `prophet`, `neural_prophet`, `darts`, `ensemble`

### examples
```bash
python demo/plot_forecasts.py --input demo/out/forecasts.csv \
  --algos sma,es,hw,prophet,ensemble --title "Forecast Comparison" \
  --output demo/out/comparison.png

python demo/plot_forecasts.py --input demo/out/forecasts.csv \
  --figsize 16,10 --dpi 150 --output demo/out/high_res.png
```

### visual features
- actual data plotted as solid blue line.
- forecasts drawn as dashed colored lines.
- legend enumerates selected algorithms.
- light grid for readability.

---

## workflow examples
### complete demo
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat.csv

python demo/add_spikes.py --input demo/input/daily_flat.csv \
  --output demo/input/daily_flat_spikes.csv --max-pct 0.10 --prob 0.05

python forecast.py --input demo/input/daily_flat_spikes.csv \
  --date-column PeriodStart --value-column Cost --ensemble \
  > demo/out/forecasts.csv

python demo/filter_forecast_horizon.py --input demo/out/forecasts.csv \
  --output demo/out/next_month.csv --days 30

python demo/plot_forecasts.py --input demo/out/next_month.csv \
  --algos sma,es,hw,prophet,ensemble --title "Next Month Forecast" \
  --output demo/out/next_month.png
```

### batch processing
```bash
for pattern in flat upward_trend seasonal; do
  python demo/generate_series.py \
    --pattern $pattern --granularity daily --periods 365 \
    --out demo/input/daily_${pattern}.csv
done

for pattern in flat upward_trend seasonal; do
  python forecast.py \
    --input demo/input/daily_${pattern}.csv \
    --date-column PeriodStart --value-column Cost \
    --ensemble > demo/out/daily_${pattern}_forecasts.csv
done
```

---

## tips and best practices
- use `--noise 0.0` for deterministic baseline datasets.
- log optional dependency warnings to confirm enabled algorithms.
- align plot titles and filenames with the scenario naming.
- generate high-resolution plots (`--dpi 150`) for presentations.
- combine with [demo scenarios](./demo-scenarios) to stay consistent with naming conventions.
