# demo scenarios

Forecast demo scenarios (daily inputs across one year) with reproducible commands and helper functions. All scenarios share the same conventions:
- inputs live under `demo/input/`
- outputs (forecasts and plots) under `demo/out/`
- date column: `PeriodStart`
- value column: `Cost`

> **Tip:** Combine with [forecasting tool](../tools/forecasting-tool) and [demo walkthrough](./demo-walkthrough) for narration-friendly runs.

---

## quick links
- [setup](#setup)
- [helper functions](#helper-functions)
- [scenario 1: flat (no noise)](#scenario-1-flat-no-noise)
- [scenario 2: predictable growth](#scenario-2-predictable-growth-no-noise)
- [scenario 3: flat with spikes ≤10%](#scenario-3-flat-with-spikes-leq10)
- [scenario 4: flat with spikes ≤20%](#scenario-4-flat-with-spikes-leq20)
- [scenario 5: growth with spikes ≤10%](#scenario-5-growth-with-spikes-leq10)
- [scenario 6: growth with spikes ≤20%](#scenario-6-growth-with-spikes-leq20)
- [notes](#notes)

---

## setup
```bash
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p demo/input demo/out
```

## helper functions
### filter forecast horizon
```bash
# Usage: filter_forecast_horizon <in_csv> <out_csv> <days>
filter_forecast_horizon() {
  IN_CSV="$1"; OUT_CSV="$2"; DAYS="$3";
  python - "$IN_CSV" "$OUT_CSV" "$DAYS" << 'PY'
import sys, pandas as pd

in_csv, out_csv, days = sys.argv[1], sys.argv[2], int(sys.argv[3])
df = pd.read_csv(in_csv)
df['PeriodStart'] = pd.to_datetime(df['PeriodStart'])

forecast_cols = ['sma','es','hw','arima','sarima','theta','prophet','neural_prophet','darts','ensemble']
forecast_only = df[df[forecast_cols].notna().any(axis=1)].copy()
start = forecast_only['PeriodStart'].min()
end = start + pd.Timedelta(days=days)
focused = df[(df['PeriodStart'] >= start) & (df['PeriodStart'] < end)]
focused.to_csv(out_csv, index=False)
print(f"Wrote {len(focused)} rows to {out_csv}")
PY
}
```

### add bounded spikes
```bash
# Usage: add_spikes <in_csv> <out_csv> <max_pct> <daily_prob>
add_spikes() {
  IN_CSV="$1"; OUT_CSV="$2"; MAX_PCT="$3"; PROB="$4";
  python - "$IN_CSV" "$OUT_CSV" "$MAX_PCT" "$PROB" << 'PY'
import sys, numpy as np, pandas as pd

in_csv, out_csv, max_pct, prob = sys.argv[1], sys.argv[2], float(sys.argv[3]), float(sys.argv[4])
rng = np.random.default_rng(42)
df = pd.read_csv(in_csv)
values = df['Cost'].to_numpy(dtype=float)
mask = rng.random(values.shape[0]) < prob
mult = 1.0 + rng.uniform(0.0, max_pct, size=values.shape[0])
values_spiked = values.copy()
values_spiked[mask] = values[mask] * mult[mask]
df['Cost'] = values_spiked
df.to_csv(out_csv, index=False)
print(f"Spikes applied to {mask.sum()} days (max {max_pct*100:.0f}%); wrote {out_csv}")
PY
}
```

---

## scenario 1: flat (no noise)
```bash
python demo/generate_series.py \
  --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 \
  --out demo/input/daily_flat.csv

python forecast_costs.py \
  --input demo/input/daily_flat.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_forecasts.csv

filter_forecast_horizon demo/out/daily_flat_forecasts.csv demo/out/daily_flat_next_month.csv 30
filter_forecast_horizon demo/out/daily_flat_forecasts.csv demo/out/daily_flat_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_flat_forecasts.csv demo/out/daily_flat_next_year.csv 365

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

## scenario 2: predictable growth (no noise)
```bash
python demo/generate_series.py \
  --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 \
  --out demo/input/daily_growth.csv

python forecast_costs.py --input demo/input/daily_growth.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_forecasts.csv

filter_forecast_horizon demo/out/daily_growth_forecasts.csv demo/out/daily_growth_next_month.csv 30
filter_forecast_horizon demo/out/daily_growth_forecasts.csv demo/out/daily_growth_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_growth_forecasts.csv demo/out/daily_growth_next_year.csv 365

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

## scenario 3: flat with spikes ≤10%
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat_10_base.csv

add_spikes demo/input/daily_flat_10_base.csv demo/input/daily_flat_spikes_10.csv 0.10 0.05

python forecast_costs.py --input demo/input/daily_flat_spikes_10.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_spikes_10_forecasts.csv

filter_forecast_horizon demo/out/daily_flat_spikes_10_forecasts.csv demo/out/daily_flat_spikes_10_next_month.csv 30
filter_forecast_horizon demo/out/daily_flat_spikes_10_forecasts.csv demo/out/daily_flat_spikes_10_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_flat_spikes_10_forecasts.csv demo/out/daily_flat_spikes_10_next_year.csv 365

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

## scenario 4: flat with spikes ≤20%
```bash
python demo/generate_series.py --pattern flat --granularity daily --periods 365 \
  --baseline 100 --noise 0.0 --out demo/input/daily_flat_20_base.csv

add_spikes demo/input/daily_flat_20_base.csv demo/input/daily_flat_spikes_20.csv 0.20 0.05

python forecast_costs.py --input demo/input/daily_flat_spikes_20.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_flat_spikes_20_forecasts.csv

filter_forecast_horizon demo/out/daily_flat_spikes_20_forecasts.csv demo/out/daily_flat_spikes_20_next_month.csv 30
filter_forecast_horizon demo/out/daily_flat_spikes_20_forecasts.csv demo/out/daily_flat_spikes_20_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_flat_spikes_20_forecasts.csv demo/out/daily_flat_spikes_20_next_year.csv 365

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

## scenario 5: growth with spikes ≤10%
```bash
python demo/generate_series.py --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 --out demo/input/daily_growth_10_base.csv

add_spikes demo/input/daily_growth_10_base.csv demo/input/daily_growth_spikes_10.csv 0.10 0.05

python forecast_costs.py --input demo/input/daily_growth_spikes_10.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_spikes_10_forecasts.csv

filter_forecast_horizon demo/out/daily_growth_spikes_10_forecasts.csv demo/out/daily_growth_spikes_10_next_month.csv 30
filter_forecast_horizon demo/out/daily_growth_spikes_10_forecasts.csv demo/out/daily_growth_spikes_10_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_growth_spikes_10_forecasts.csv demo/out/daily_growth_spikes_10_next_year.csv 365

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

## scenario 6: growth with spikes ≤20%
```bash
python demo/generate_series.py --pattern upward_trend --granularity daily --periods 365 \
  --baseline 100 --trend 0.5 --noise 0.0 --out demo/input/daily_growth_20_base.csv

add_spikes demo/input/daily_growth_20_base.csv demo/input/daily_growth_spikes_20.csv 0.20 0.05

python forecast_costs.py --input demo/input/daily_growth_spikes_20.csv \
  --date-column PeriodStart --value-column Cost \
  --ensemble > demo/out/daily_growth_spikes_20_forecasts.csv

filter_forecast_horizon demo/out/daily_growth_spikes_20_forecasts.csv demo/out/daily_growth_spikes_20_next_month.csv 30
filter_forecast_horizon demo/out/daily_growth_spikes_20_forecasts.csv demo/out/daily_growth_spikes_20_next_quarter.csv 90
filter_forecast_horizon demo/out/daily_growth_spikes_20_forecasts.csv demo/out/daily_growth_spikes_20_next_year.csv 365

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

---

## notes
- install optional dependencies to populate `arima`/`sarima` and other columns (`pip install statsmodels`).
- `add_spikes` uses a deterministic seed for reproducibility.
- neural prophet may revert to constant predictions on flat series, emitting `[neuralprophet-constant]` in stderr.
- combine with [demo walkthrough](./demo-walkthrough) for presentation-ready narration.
