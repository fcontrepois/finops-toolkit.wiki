### Anomaly Detection (Forecast) Tool

Detect suspicious jumps in forecasted costs. Designed to be used after generating forecasts, with flexible thresholds, metrics, and grouping.

Note: This refers to the forecast-based anomaly detection workflow described in the main README. If a shell wrapper is used in your environment (e.g., `aws/anomaly_detection_forecast.sh`), the flags below apply similarly.

#### Overview
- Compares forecasted values to recent baselines
- Flags percentage changes above a threshold
- Supports different groupings and metrics

#### CLI Examples
```bash
# Flag changes over 20%
bash aws/anomaly_detection_forecast.sh --threshold 20

# Custom metric and grouping
bash aws/anomaly_detection_forecast.sh --threshold 10 --granularity daily --metric UnblendedCost
bash aws/anomaly_detection_forecast.sh --threshold 15 --method es
bash aws/anomaly_detection_forecast.sh --threshold 10 --group SERVICE
bash aws/anomaly_detection_forecast.sh --threshold 10 --group TAG --tag-key Owner
bash aws/anomaly_detection_forecast.sh --threshold 10 --granularity daily --metric BlendedCost --group ALL --method prophet
```

#### Key Flags
- `--threshold` percentage change to flag as anomaly
- `--granularity` matches forecasting/cost data granularity
- `--metric` cost metric (e.g., UnblendedCost)
- `--group` grouping (`SERVICE|LINKED_ACCOUNT|TAG|ALL`)
- `--tag-key` when using `--group TAG`
- `--method` which forecasting method to use as the source (e.g., `es`, `prophet`)

#### Tips
- Run after producing forecasts so the chosen method column exists
- Start with a higher threshold (e.g., 20%) and tune down
- Maintain consistent granularity between cost data and forecasts

#### See Also
- [Forecasting Tool](forecasting-tool): generate the forecast inputs
- [Cost and Usage Tool](cost-and-usage-tool): produce the base cost time series
- [Budget Analysis Tool](budget-analysis-tool): assess impact on budgets
