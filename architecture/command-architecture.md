# command architecture

The FinOps Toolkit treats every CLI command as a standalone building block that composes cleanly with Unix pipelines. This page maps the architectural principles, command categories, and workflow patterns that keep the toolkit cohesive.

> **Looking for standards?** Start with [coding standards](../foundation/coding-standards). Want to see the patterns applied? Check the [forecasting tool](../tools/forecasting-tool) and the [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo).

---

## quick links
- [overview](#overview)
- [architecture principles](#architecture-principles)
- [command categories](#command-categories)
- [data flow patterns](#data-flow-patterns)
- [command interface standards](#command-interface-standards)
- [data format standards](#data-format-standards)
- [command development patterns](#command-development-patterns)
- [performance considerations](#performance-considerations)
- [security considerations](#security-considerations)
- [monitoring and observability](#monitoring-and-observability)
- [extension points](#extension-points)
- [refactoring case study](#refactoring-case-study-cost_and_usagepy)
- [best practices](#best-practices)
- [see also](#see-also)

---

## overview
This document explains how FinOps Toolkit commands are structured, how they interoperate, and the architectural guardrails that keep the ecosystem predictable. Use it when designing new commands or reviewing architecture changes.

## architecture principles
### 1. command independence
- **no shared code**: every `aws/` command is self-contained.
- **no shared state**: commands avoid global state, shared configs, or hidden caches.
- **self-contained logic**: each script owns its business rules.
- **isolated testing**: each command can be tested without the rest of the toolkit.

### 2. pipe-based composition
- **stdin/stdout interfaces**: stream data through standard pipes.
- **CSV lingua franca**: default exchange format.
- **streaming friendly**: design for incremental processing when possible.
- **graceful failure**: propagate errors cleanly along pipelines.

### 3. single responsibility
- **narrow scope**: do one thing extremely well.
- **clear boundaries**: no overlapping responsibilities.
- **composable**: build complex workflows by chaining commands.
- **extensible**: add new behavior via new commands, not edits to old ones.

## command categories
### 1. data source commands
Fetch data from external systems (AWS APIs, files, databases).

**characteristics**
- handle auth/configuration.
- emit structured data through stdout.
- respect API rate limits and pagination.

**examples**
- `cost_and_usage.py` (AWS Cost Explorer)
- `billing_data.py`
- `usage_reports.py`

**inputs** command-line arguments, config files.

**outputs** CSV data to stdout.

### 2. data processing commands
Transform, filter, or enrich data streams.

**characteristics**
- read CSV from stdin or file.
- apply deterministic transformations.
- enforce data validation.

**examples**
- `forecast.py`
- `anomaly_detection.py`
- `cost_optimization.py`

**inputs** CSV from stdin or file.

**outputs** CSV to stdout.

### 3. data analysis commands
Perform deeper analytics, modeling, or summarization.

**characteristics**
- run statistical or ML routines.
- produce insights, aggregations, or scoring outputs.

**examples**
- `trend_analysis.py`
- `budget_analysis.py`
- `efficiency_metrics.py`

**inputs** processed CSV.

**outputs** CSV reports or JSON payloads.

### 4. output commands
Format results for humans or downstream systems.

**characteristics**
- transform to reports, dashboards, or alerts.
- support multiple render targets (stdout, files, APIs).

**examples**
- `report_generator.py`
- `alert_generator.py`
- `dashboard_data.py`

**inputs** CSV from stdin.

**outputs** formatted text, HTML, JSON, or other specified formats.

## data flow patterns
### 1. linear pipeline
```bash
python aws/cost_and_usage.py --granularity daily \
| python forecast.py --method sma \
| python aws/anomaly_detection.py --threshold 20
```

### 2. parallel processing
```bash
python aws/cost_and_usage.py --granularity daily --group SERVICE \
| python forecast.py --method sma > service_forecasts.csv &

python aws/cost_and_usage.py --granularity daily --group ACCOUNT \
| python forecast.py --method es > account_forecasts.csv &

wait
```

### 3. conditional routing
```bash
python aws/cost_and_usage.py --granularity daily \
| python aws/data_router.py --condition "cost > 1000" \
| python aws/high_cost_analysis.py
```

### 4. aggregation and splitting
```bash
# aggregate multiple services
python aws/cost_and_usage.py --granularity daily --group SERVICE \
| python aws/aggregate_costs.py --group-by service_type

# split by account
python aws/cost_and_usage.py --granularity daily --group ACCOUNT \
| python aws/split_by_account.py
```

## command interface standards
### input handling
```python
def get_input_data(args) -> pd.DataFrame:
    if args.input_file:
        return read_from_file(args.input_file)
    if not sys.stdin.isatty():
        return read_from_stdin()
    handle_error("No input data provided")
```

### output handling
```python
def write_output(data: pd.DataFrame, format_type: str) -> None:
    if format_type == "csv":
        data.to_csv(sys.stdout, index=False)
    elif format_type == "json":
        data.to_json(sys.stdout, orient="records", indent=2)
    else:
        handle_error(f"Unsupported output format: {format_type}")
```

### error handling
Reuse the shared helper defined in the coding standards.

```python
def handle_error(message: str, exit_code: int = 1) -> None:
    print(f"Error: {message}", file=sys.stderr)
    sys.exit(exit_code)
```

## data format standards
### csv baseline
- UTF-8 encoding
- Comma-separated values with headers
- ISO date formats (`YYYY-MM-DD`)
- Six-decimal precision for monetary values
- Empty strings for missing values (avoid `NaN`)

**canonical columns**
- `PeriodStart`, `PeriodEnd`
- `Service`, `Account`, `Tag:Key`
- `UnblendedCost`, `BlendedCost`
- `UsageQuantity`, `Unit`

### json baseline
- UTF-8 encoding
- Two-space indentation by default
- snake_case fields
- ISO date strings
- Type-safe numbers

**example structure**
```json
{
  "metadata": {
    "command": "command_name",
    "version": "1.0.0",
    "timestamp": "2025-01-01T00:00:00Z",
    "parameters": {}
  },
  "data": [
    {
      "period_start": "2025-01-01",
      "service": "EC2",
      "cost": 100.50
    }
  ]
}
```

## command development patterns
### structure template
```python
"""Command Name: [command_name]"""

import argparse
import sys
from typing import Optional, Dict, Any

import pandas as pd

CONSTANT_NAME = "value"


def create_argument_parser() -> argparse.ArgumentParser:
    # ...
    pass


def read_input_data(args) -> pd.DataFrame:
    # ...
    pass


def validate_input_data(df: pd.DataFrame) -> None:
    # ...
    pass


def process_data(df: pd.DataFrame, args) -> pd.DataFrame:
    # ...
    pass


def write_output(data: pd.DataFrame, args) -> None:
    # ...
    pass


def main() -> None:
    parser = create_argument_parser()
    args = parser.parse_args()
    df = read_input_data(args)
    validate_input_data(df)
    result_df = process_data(df, args)
    write_output(result_df, args)


if __name__ == "__main__":
    main()
```

### testing pattern
```python
class TestHandleError:
    def test_handle_error_default_exit_code(self, capsys):
        with pytest.raises(SystemExit) as exc_info:
            handle_error("Test error message")
        assert exc_info.value.code == 1
        assert "Error: Test error message" in capsys.readouterr().err
```

## performance considerations
### memory management
- stream data when possible.
- leverage generators and chunked reads.

### processing efficiency
- align algorithms with expected data size/shape.
- expose fast paths or caching where useful.
- surface progress feedback for long jobs.

### i/o optimization
- batch file interactions.
- retry transient network faults.
- minimize redundant serialization.

## security considerations
### input validation
- sanitize file paths and user inputs.
- enforce type/format expectations.
- guard against injection vectors.

### credential management
- never hardcode credentials.
- prefer environment variables or secure stores.
- document security requirements upfront.

### data privacy
- avoid logging sensitive fields.
- follow retention policies.
- maintain access controls for outputs.

## monitoring and observability
### logging
- log key operations, warnings, and errors.
- apply structured logging when possible.
- scrub sensitive data from logs.

### metrics
- capture execution counts and durations.
- monitor resource usage.
- track success/failure ratios.

### error reporting
- provide clear, actionable messages.
- include context (resource, identifiers).
- ensure consistent exit codes.

## extension points
### plugin architecture
Extend commands by introducing new modules rather than modifying existing ones.
- custom algorithms, formats, validators, transformers.

### configuration
Support layered configuration:
- environment variables
- config files
- CLI overrides
- sensible defaults

### integration
Design commands to integrate with:
- external APIs (AWS, third-party)
- file systems (local, remote)
- databases or data warehouses
- messaging systems for async workflows

## refactoring case study: cost_and_usage.py
### highlights
- updated header template, standardized `handle_error`, modular parser function.
- comprehensive type hints and reorganized imports.

### testing strategy
- 32 test cases spanning unit/integration coverage.
- temporary files for output validation.
- AWS CLI integration tests wrapped in `@pytest.mark.skipif`.

### backward compatibility
- preserved all CLI flags and behavior.
- maintained pipe compatibility.
- verified real AWS scenarios.

### lessons learned
- temporary files outperform stdout capture for reliability.
- skip markers keep tests portable.
- manual smoke tests inform automated coverage.
- incremental refactoring beats big rewrites.

### checklist
1. understand existing code and behavior.
2. implement high-priority changes (header, error handling, parser extraction, type hints).
3. design and automate tests before large refactors.
4. keep documentation in sync with refactoring outcomes.

## best practices
### development
- write tests first when feasible.
- prefer type hints and PEP 8 style.
- document public interfaces.

### testing
- use temporary files for output verification.
- include both success and failure paths.
- integrate real-world scenarios when possible.

### deployment
- rely on virtual environments.
- pin dependencies.
- document installation and runtime requirements.

### maintenance
- update dependencies regularly.
- monitor security advisories.
- provide migration notes during breaking changes.
- maintain backward compatibility when possible.

## see also
- [coding standards](../foundation/coding-standards)
- [forecasting tool](../tools/forecasting-tool)
- [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo)
