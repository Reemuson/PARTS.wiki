# Command-Line Interface

PARTS is invoked from the command line and operates on a JSON configuration
file describing the label sheet to generate.

---

## Basic Invocation

The simplest form is:

    python main.py <config.json>

Example:

    python main.py ./src/config/leds_config.json

---

## Configuration File Selection

PARTS accepts the configuration file in two ways.

Positional argument:

    python main.py <config.json>

Explicit flag:

    python main.py --config <config.json>

If both are provided, --config takes precedence.

---

## Output Control

Specify output path:

    python main.py <config.json> --output ./out/labels.pdf

If --output is not provided, PARTS generates a default output path:

    ./out/<timestamp>_<title>.pdf

---

## Verbosity and Output Control

Quiet mode suppresses all non-error output:

    python main.py <config.json> --quiet

Verbose mode enables additional diagnostic output:

    python main.py <config.json> --verbose

---

## Machine-Readable Output

Emit machine-readable status output:

    python main.py <config.json> --json

This mode is intended for scripting and automation.

---

## Full Option Summary

| Argument                      |  Description |
| ----------------------------- | --------------------------------------------- |
| `<config>`                    | Path to job configuration JSON (positional) |
| `--config <path>`             | Path to job configuration JSON (overrides positional) |
| `--output <path>`             | Output PDF path |
| `--quiet`                     | Suppress non-error output |
| `--verbose`                   | Enable extra diagnostic output |
| `--json`                      | Emit machine-readable JSON status |

---

## Examples

    python main.py ./src/config/leds_config.json
    python main.py --config ./src/config/leds_config.json
    python main.py ./cfg.json --output ./out/labels.pdf
    python main.py ./cfg.json --json

---

## Error Handling

If no configuration file is provided, PARTS exits with a usage error:

    Missing config path
    Provide <config.json> or --config <config.json>

---

## Notes

- Exactly one configuration file is required
- PARTS does not prompt interactively
- All errors are reported to stderr
