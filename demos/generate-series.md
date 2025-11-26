# generate series

`generate_series.py` creates deterministic time series datasets for demos, tests, and regression suites. Output columns default to `PeriodStart` and `Cost`, making the CSVs drop-in compatible with `forecast.py`.

---

## quick links
- [install and setup](#install-and-setup)
- [cli usage](#cli-usage)
- [arguments](#arguments)
- [examples](#examples)
- [notes](#notes)
- [see also](#see-also)

---

## install and setup
```bash
source .venv/bin/activate
pip install -r requirements.txt
```

## cli usage
```bash
python demo/generate_series.py \
  --pattern {flat,upward_trend,downward_trend,seasonal,step_change,spike} \
  --granularity {daily,monthly} \
  --periods <N> \
  [--baseline <float>] [--trend <float>] \
  [--season-length <int>] [--amplitude <float>] \
  [--noise <0..1>] \
  [--step-index <int>] [--step-size <float>] \
  [--spike-index <int>] [--spike-size <float>] \
  [--date-column <str>] [--value-column <str>] \
  [--start YYYY-MM-DD] \
  --out <path.csv>
```

## arguments
- **pattern** shape of the series
  - `flat` constant baseline
  - `upward_trend` linear growth by `trend`
  - `downward_trend` symmetrical decline
  - `seasonal` sine seasonality + optional trend
  - `step_change` jump at `step-index`
  - `spike` one-off spike at `spike-index`
- **granularity** `daily` or `monthly`
- **periods** number of rows (default 36)
- **baseline** base value (default 100)
- **trend** per-period delta (negative allowed)
- **season-length** cycle length (e.g., 30 for daily monthly-ish pattern)
- **amplitude** seasonal amplitude
- **noise** multiplicative noise standard deviation (0 disables randomness)
- **step-index / step-size** configure step change
- **spike-index / spike-size** configure single spike
- **date-column / value-column** override column names
- **start** first date (defaults to today; monthly sets day=1)
- **out** CSV destination

## examples
### one-year daily datasets
```bash
# flat, no noise
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat.csv

# predictable growth
python demo/generate_series.py --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 --out demo/input/daily_growth.csv

# single spike on day 120
python demo/generate_series.py --pattern spike --granularity daily --periods 365 \
  --baseline 100 --spike-index 120 --spike-size 20 --noise 0.0 \
  --out demo/input/daily_flat_spike.csv

# step change halfway
python demo/generate_series.py --pattern step_change --granularity daily --periods 365 \
  --baseline 100 --step-size 50 --noise 0.0 --out demo/input/daily_flat_step.csv

# seasonal with mild growth
python demo/generate_series.py --pattern seasonal --granularity daily --periods 365 \
  --baseline 100 --season-length 30 --amplitude 15 --trend 0.2 --noise 0.05 \
  --out demo/input/daily_seasonal_growth.csv
```

### piping into forecasting
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat.csv

python forecast.py --input demo/input/daily_flat.csv \
  --date-column PeriodStart --value-column Cost --ensemble \
  > demo/out/daily_flat_forecasts.csv
```

## notes
- deterministic RNG ensures reproducibility for tests and demos.
- values are clamped to avoid negative costs.
- integrate with [demo scenarios](./demo-scenarios) for end-to-end reproductions.

## see also
- [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo): interactive walkthrough
- [demo overview](./demo-overview)
- [demo tools](./demo-tools)
- [demo scenarios](./demo-scenarios)
- [forecasting tool](../tools/forecasting-tool)
