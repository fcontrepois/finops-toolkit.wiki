# demo overview

The FinOps Toolkit demo suite showcases forecasting workflows from synthetic data generation to visualization. Use these pages as a guide for running scripted demos, reproducing datasets, or adapting scenarios for workshops.

> **Start here** if you want the story-first script. Jump to the interactive [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo) for an interactive experience, or [demo scenarios](./demo-scenarios) for copy-paste reproduction steps.

---

## quick links
- [purpose](#purpose)
- [toolchain at a glance](#toolchain-at-a-glance)
- [core workflows](#core-workflows)
- [enable optional models](#enable-optional-models)
- [resources](#resources)

---

## purpose
- illustrate how forecasting commands compose with the toolkit's standards.
- provide reproducible datasets for comparing algorithms.
- offer reference scripts for live demos or recorded walkthroughs.

## interactive demo
> **🎯 Try it now**: Visit the [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo) for an interactive experience with your own data or explore the built-in scenarios.

## toolchain at a glance
| asset | description | doc |
| --- | --- | --- |
| `generate_series.py` | deterministic time series generator | [generate series](./generate-series) |
| `add_spikes.py` | inject bounded anomalies | [demo tools](./demo-tools) |
| `filter_forecast_horizon.py` | slice forecast horizons | [demo tools](./demo-tools) |
| `plot_forecasts.py` | render comparison plots | [demo tools](./demo-tools) |
| `forecast.py` | main forecasting CLI | [forecasting tool](../tools/forecasting-tool) |

## core workflows
1. **prepare environment**: create virtualenv, install requirements, ensure `demo/input` and `demo/out` directories exist.
2. **generate data** with `generate_series.py` (flat, growth, seasonal, etc.).
3. **optionally mutate** with `add_spikes.py` or other transformers.
4. **forecast** using `forecast.py` (ensemble baseline plus optional models).
5. **focus horizons** with `filter_forecast_horizon.py`.
6. **visualize** using `plot_forecasts.py` for month/quarter/year plots.

## enable optional models
- install optional dependencies (`statsmodels`, `pmdarima`, `u8darts`, `neuralprophet`).
- pass `--neural-prophet` or `--darts-algorithm <algo>` flags to include advanced columns.
- watch stderr for warning tags like `[neuralprophet-missing]`.

## resources
- [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo): interactive walkthrough with all scenarios
- [demo scenarios](./demo-scenarios): reproducible command sets per scenario.
- [demo tools](./demo-tools): detailed CLI parameters for helper scripts.
- [generate series](./generate-series): deep dive on the synthetic data generator.
- [forecasting tool](../tools/forecasting-tool): full CLI documentation.
