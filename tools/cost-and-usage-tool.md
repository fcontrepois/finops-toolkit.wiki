### Cost and Usage Tool (`aws/cost_and_usage.py`)

The Cost and Usage tool fetches AWS Cost Explorer data and outputs it as CSV or JSON for downstream analysis and forecasting. It supports flexible granularity, grouping, and interval aggregation.

#### Overview
- Pulls costs from AWS Cost Explorer via AWS CLI credentials
- Granularity: hourly, daily, or monthly
- Group by: SERVICE, LINKED_ACCOUNT, TAG, or ALL
- Interval rollups: day, week, month, quarter, semester, year
- Streams results to stdout for easy piping into other tools

#### CLI
```bash
python aws/cost_and_usage.py --help
```

#### Key Arguments
- `--granularity` one of `hourly`, `daily`, `monthly` (required)
- `--interval` `day|week|month|quarter|semester|year` (optional)
- `--include-today` include the current day in results (optional)
- `--group` `SERVICE|LINKED_ACCOUNT|TAG|ALL` (default: `SERVICE`)
- `--tag-key` tag key when `--group TAG`
- `--metrics` e.g. `UnblendedCost`, `BlendedCost`, `AmortizedCost`
- `--start`, `--end` custom date range `YYYY-MM-DD`
- `--output-format` `csv|json` (default: `csv`)
- `--verbose` print debug information

#### Examples
```bash
# Daily costs by service (CSV)
python aws/cost_and_usage.py --granularity daily --group SERVICE

# Weekly rollup, daily granularity
python aws/cost_and_usage.py --granularity daily --interval week --group SERVICE

# Group by tag
python aws/cost_and_usage.py --granularity daily --group TAG --tag-key Environment

# JSON output
python aws/cost_and_usage.py --granularity daily --output-format json

# Save to file
python aws/cost_and_usage.py --granularity monthly --group SERVICE --output-format csv > my-costs.csv
```

#### Output
- CSV or JSON printed to stdout
- Columns include period start/end, metric value, and group fields

#### Tips
- Ensure AWS CLI credentials allow Cost Explorer access
- Use `--interval` for calendar rollups without losing underlying granularity
- Pipe directly into forecasting or budget analysis tools

#### See Also
- [Forecasting Tool](forecasting-tool): forecasting future spend
- [Budget Analysis Tool](budget-analysis-tool): compare actuals to budgets
- [Anomaly Detection (Forecast)](anomaly-detection-forecast-tool): flag suspicious jumps in forecasts
