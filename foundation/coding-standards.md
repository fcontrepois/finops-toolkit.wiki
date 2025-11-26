# coding standards

The FinOps Toolkit embraces a command-line-first mindset modeled after mature CLI ecosystems. Use this page as the canonical reference before shipping or reviewing any command.

> Looking for complementary topics? Visit [command architecture](../architecture/command-architecture) for design patterns and [forecasting tool](../tools/forecasting-tool) to see the standards in action.

---

## quick links
- [overview](#overview)
- [core principles](#core-principles)
- [file structure standards](#file-structure-standards)
- [command-line interface standards](#command-line-interface-standards)
- [data format standards](#data-format-standards)
- [error handling standards](#error-handling-standards)
- [testing standards](#testing-standards)
- [documentation standards](#documentation-standards)
- [performance standards](#performance-standards)
- [security standards](#security-standards)
- [version control standards](#version-control-standards)
- [dependencies](#dependencies)
- [refactoring guidelines](#refactoring-guidelines)
- [examples](#examples)
- [see also](#see-also)

---

## overview
This document sets coding and architectural expectations for every command in the FinOps Toolkit. All scripts under `aws/` must comply to guarantee composability, maintainability, and operational reliability.

## core principles
### 1. unix philosophy
- **do one thing well**: each command has a single, well-defined purpose.
- **compose with pipes**: commands must work together via stdin/stdout.
- **text-first**: all exchange happens through structured text formats.
- **fail fast**: exit with meaningful codes when things break.

### 2. independence
- **no shared code**: each command is self-contained.
- **no cross-imports**: commands must not import from other toolkit commands.
- **self-sufficient**: bundle all logic and dependencies per command.
- **standard library first**: prefer Python stdlib before third-party packages.

### 3. interoperability
- **consistent i/o**: follow the same input/output patterns everywhere.
- **structured data**: CSV is the lingua franca.
- **predictable errors**: share exit code semantics and messaging format.
- **documented behavior**: comprehensive inline and external docs.

## file structure standards
### command file naming
- use snake_case: `command_name.py`.
- keep names descriptive: `cost_and_usage.py`, `budget_analysis.py`.
- avoid grab bags: never create `utils.py`, `helpers.py`, or `common.py`.

### file header template
```python
#!/usr/bin/env python3
# MIT License
#
# Copyright (c) 2025 Frank Contrepois
#
# Permission is hereby granted, free of charge, to any person obtaining a copy
# of this software and associated documentation files (the "Software"), to deal
# in the Software without restriction, including without limitation the rights
# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
# copies of the Software, and to permit persons to whom the Software is
# furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in all
# copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
# OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
# SOFTWARE.

"""
Command Name: [brief description]

Purpose:
    [Detailed explanation of the command's purpose and use cases.]

Input Format:
    [Description of expected input format when reading from stdin.]

Output Format:
    [Description of output format written to stdout.]

Error Handling:
    [Description of error conditions and exit codes.]

Dependencies:
    [List of required Python packages and system tools.]

Examples:
    [CLI examples showing usage patterns.]

Author: Frank Contrepois
License: MIT
"""

# standard library imports first
import argparse
import sys
import csv
from datetime import datetime
from typing import Optional, Dict, Any

# third-party imports second
import pandas as pd

# command-specific constants
CONSTANT_NAME = "value"
```

## command-line interface standards
### argument parser structure
```python
def create_argument_parser() -> argparse.ArgumentParser:
    """Configure the argument parser."""
    parser = argparse.ArgumentParser(
        description="[one-line description]",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
    # basic usage
    python aws/command_name.py --required-arg value

    # with pipe
    python aws/other_command.py | python aws/command_name.py --input-format csv

    # error handling
    python aws/command_name.py --invalid-arg  # exits with code 1
        """
    )

    parser.add_argument(
        "--required-arg",
        required=True,
        help="description of required argument",
    )
    parser.add_argument(
        "--optional-arg",
        default="default_value",
        help="description of optional argument",
    )
    parser.add_argument(
        "--flag",
        action="store_true",
        help="description of boolean flag",
    )
    parser.add_argument(
        "--choice",
        choices=["option1", "option2", "option3"],
        default="option1",
        help="description of choice argument",
    )
    return parser
```

### input handling
#### reading from stdin
```python
def read_input_from_stdin() -> pd.DataFrame:
    if sys.stdin.isatty():
        print("Error: No input data provided via stdin.", file=sys.stderr)
        sys.exit(1)

    try:
        df = pd.read_csv(sys.stdin)
        if df.empty:
            print("Error: Input data is empty.", file=sys.stderr)
            sys.exit(1)
        return df
    except Exception as exc:
        print(f"Error: Failed to parse input data: {exc}", file=sys.stderr)
        sys.exit(1)
```

#### reading from file
```python
def read_input_from_file(filepath: str) -> pd.DataFrame:
    if not os.path.isfile(filepath):
        print(f"Error: Input file '{filepath}' does not exist.", file=sys.stderr)
        sys.exit(1)

    try:
        df = pd.read_csv(filepath)
        if df.empty:
            print("Error: Input file is empty.", file=sys.stderr)
            sys.exit(1)
        return df
    except Exception as exc:
        print(f"Error: Failed to read input file: {exc}", file=sys.stderr)
        sys.exit(1)
```

### output handling
#### writing CSV
```python
def write_csv_output(df: pd.DataFrame, include_header: bool = True) -> None:
    df.to_csv(sys.stdout, index=False, header=include_header)
```

#### writing JSON
```python
def write_json_output(data: Dict[str, Any], indent: int = 2) -> None:
    json.dump(data, sys.stdout, indent=indent)
    sys.stdout.write("\n")
```

## data format standards
### csv requirements
- headers must be descriptive.
- dates use ISO format (`YYYY-MM-DD`).
- costs maintain 6 decimal places.
- missing values appear as empty strings (not `NaN`/`null`).
- encoding is UTF-8.

### canonical columns
- `PeriodStart`, `PeriodEnd`
- `Service`, `Account`, `Tag:Key`
- `UnblendedCost`, `BlendedCost`
- `UsageQuantity`, `Unit`

### json requirements
- maintain a consistent nested structure.
- represent dates as ISO strings.
- choose appropriate numeric types.
- arrays hold multi-valued data; dicts group related fields.

## error handling standards
### exit codes
- `0` success
- `1` general failure (arguments, data processing)
- `2` file I/O issues
- `3` data validation errors (missing columns, invalid formats)
- `4` external dependency faults (AWS CLI not configured, missing tools)

### error helper
```python
def handle_error(message: str, exit_code: int = 1) -> None:
    print(f"Error: {message}", file=sys.stderr)
    sys.exit(exit_code)
```

### validating columns
```python
def validate_required_columns(df: pd.DataFrame, required_columns: list) -> None:
    missing = [col for col in required_columns if col not in df.columns]
    if missing:
        handle_error(f"Missing required columns: {', '.join(missing)}", 3)
```

## testing standards
### structure
- place tests under `tests/`.
- file names follow `test_command_name.py`.
- use pytest for all tests.
- mix unit and integration coverage.
- repeat the MIT header in test files.

### organization
- group related tests with classes.
- name classes descriptively, e.g. `TestHandleError`.
- ensure methods convey behavior, e.g. `test_handle_error_default_exit_code`.
- document each test with a docstring.

### coverage checklist
- unit coverage for individual functions.
- CLI invocation paths, including argument parsing.
- error handling and exit codes.
- CSV/JSON output generation.
- pipe compatibility and streaming workflows.
- boundary and edge conditions.

### techniques
- temporary files for output validation.
- `subprocess.run` for CLI exercises.
- `@pytest.mark.skipif` for optional dependencies.
- `unittest.mock` to isolate external systems.
- pytest fixtures for shared setup/teardown.

### test data
- stash inputs under `tests/input/`.
- name fixtures descriptively (e.g. `daily_costs_simple.csv`).
- include malformed/edge cases.
- tidy temporary artifacts after assertions.

### sample structure
```python
class TestHandleError:
    """Validate the handle_error helper."""

    def test_handle_error_default_exit_code(self, capsys):
        with pytest.raises(SystemExit) as exc_info:
            handle_error("Test error message")

        assert exc_info.value.code == 1
        stderr = capsys.readouterr().err
        assert "Error: Test error message" in stderr
```

## documentation standards
### inline
- every function uses a Google-style docstring.
- include types for parameters and return values.
- document raised exceptions.

### external
- each command contributes a README section.
- provide usage examples and piping patterns.
- describe inputs, outputs, edge cases, troubleshooting.

### comments
- clarify complex logic and business rules.
- never restate obvious code behavior.

## performance standards
### memory
- stream large datasets; avoid reading everything into memory.
- favor generators and chunked processing.

### execution time
- complete within reasonable timeframes.
- offer progress indicators for long tasks.
- choose algorithms proportional to workload.

### resource cleanup
- close file handles promptly.
- remove temporary files.
- prevent resource leaks.

## security standards
### input validation
- validate and sanitize user inputs.
- protect file system access.
- enforce data type/range constraints.

### credentials
- never hardcode secrets.
- rely on environment variables or secure stores.
- follow AWS best practices; document requirements.

## version control standards
### commits
- write clear, descriptive messages (conventional commits preferred).
- keep commits focused and atomic.
- reference issues when appropriate.

### code review
- require review before merge.
- enforce adherence to these standards.
- verify tests and documentation updates.

## dependencies
### python
- require Python 3.8+.
- use type hints throughout.
- follow PEP 8 style.

### external packages
- keep dependency set minimal.
- pin versions.
- document requirements.
- use virtual environments.

### system dependencies
- document OS/package prerequisites.
- check for required tools at startup.
- provide actionable error messages when missing.

## refactoring guidelines
### process (based on `cost_and_usage.py` refactor)
1. **apply high-priority changes**: header template, `handle_error`, parser extraction, type hints, organized imports.
2. **maintain backward compatibility**: preserve CLI flags, streaming behavior, AWS integrations.
3. **testing strategy**: design tests first, use temporary files, add CLI + AWS skip tests, verify pipes.
4. **documentation updates**: refresh standards with lessons learned, document new patterns, update templates.

### common patterns
- replace `print(...)`/`sys.exit(...)` with `handle_error`.
- extract parser creation to its own function.
- use temporary files when asserting output.
- expand type hints and annotations.
- order imports stdlib → third-party → module constants.

## examples
### command template
```python
#!/usr/bin/env python3
# MIT License
# ...

"""Command Name: example_command"""

import argparse
import os
import sys
from typing import Optional

import pandas as pd


def create_argument_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        description="Example command demonstrating coding standards",
        formatter_class=argparse.RawDescriptionHelpFormatter,
    )
    parser.add_argument("--input", help="Input CSV file (defaults to stdin)")
    parser.add_argument(
        "--multiplier",
        type=float,
        default=1.0,
        help="Multiplier to apply to cost values",
    )
    return parser


def read_input_data(input_file: Optional[str]) -> pd.DataFrame:
    if input_file:
        if not os.path.isfile(input_file):
            print(f"Error: Input file '{input_file}' does not exist.", file=sys.stderr)
            sys.exit(2)
        df = pd.read_csv(input_file)
    else:
        if sys.stdin.isatty():
            print("Error: No input data provided.", file=sys.stderr)
            sys.exit(1)
        df = pd.read_csv(sys.stdin)

    if df.empty:
        print("Error: Input data is empty.", file=sys.stderr)
        sys.exit(3)
    return df


def validate_input_data(df: pd.DataFrame) -> None:
    required_columns = ["PeriodStart", "Service", "UnblendedCost"]
    missing_columns = [col for col in required_columns if col not in df.columns]
    if missing_columns:
        print(
            f"Error: Missing required columns: {', '.join(missing_columns)}",
            file=sys.stderr,
        )
        sys.exit(3)


def process_data(df: pd.DataFrame, multiplier: float) -> pd.DataFrame:
    result_df = df.copy()
    result_df["ProcessedCost"] = result_df["UnblendedCost"] * multiplier
    return result_df[["PeriodStart", "Service", "ProcessedCost"]]


def main() -> None:
    parser = create_argument_parser()
    args = parser.parse_args()

    df = read_input_data(args.input)
    validate_input_data(df)

    result_df = process_data(df, args.multiplier)
    result_df.to_csv(sys.stdout, index=False)


if __name__ == "__main__":
    main()
```

## see also
- [command architecture](../architecture/command-architecture)
- [forecasting tool](../tools/forecasting-tool)
- [Forecast Demo](https://fcontrepois.github.io/finops-toolkit-ui/forecast-demo)
