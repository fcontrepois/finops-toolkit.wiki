### Budget Analysis Tool (`aws/budget_analysis.py`)

Analyze AWS budgets by comparing actual costs against budget limits. Supports single budget or all budgets, threshold alerts, and CSV/JSON output. Can consume cost data from stdin or fetch costs itself when needed.

#### Overview
- Fetches budget definitions and actual costs
- Computes variance and threshold status
- Streams analysis to stdout for easy consumption

#### CLI
```bash
python aws/budget_analysis.py --help
```

#### Key Arguments
- `--budget-name` name of a specific budget to analyze
- `--all-budgets` analyze all budgets in the account
- `--input` path to CSV input; if omitted, reads from stdin
- `--threshold` alert threshold percentage (default: 80.0)
- `--alert-on-breach` print alerts to stderr on threshold breach
- `--output-format` `csv|json` (default: `csv`)

#### Examples
```bash
# Basic budget analysis
python aws/budget_analysis.py --budget-name "Monthly-Production-Budget"

# Pipe from cost_and_usage
python aws/cost_and_usage.py --granularity daily | \
  python aws/budget_analysis.py --budget-name "Q1-Budget"

# With threshold alerts
python aws/budget_analysis.py --budget-name "Monthly-Budget" --threshold 80 --alert-on-breach

# Analyze all budgets
python aws/budget_analysis.py --all-budgets --threshold 90

# JSON output
python aws/budget_analysis.py --budget-name "Test-Budget" --output-format json
```

#### Output
- CSV or JSON rows including budget name, period, actuals, budgeted, variance, and breach status

#### Tips
- Ensure AWS Budgets API permissions are configured
- Use `--alert-on-breach` in automation to surface warnings
- Combine with forecasting to anticipate overages

#### See Also
- [Cost and Usage Tool](cost-and-usage-tool): produce input for analysis
- [Forecasting Tool](forecasting-tool): predict spend and compare to budgets
- [Anomaly Detection (Forecast)](anomaly-detection-forecast-tool): detect unusual forecast shifts
