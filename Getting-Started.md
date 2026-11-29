# Getting started

Install the package from a local checkout, execute a contract and explore how a change in retry policy or observation quality affects its verdict.

## Installation

Use Python 3.12 or later and run the following commands from the extracted repository root. Local verification was performed on Linux with Python 3.13.5; Python 3.12 is configured in CI but was not tested locally.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
outcomeatlas --version
```

On Windows PowerShell, activate the environment using `.venv\Scripts\Activate.ps1` instead. Windows was not part of local verification.

The core dependencies are Pydantic, PyYAML, Typer and Rich. SQLite is provided by Python's standard library. The runner needs no cloud credentials or external services. Dependency installation may require access to a package index.

Optional development and HTTP fixture dependencies:

```sh
python -m pip install -e '.[dev,http]'
```

`pyproject.toml` defines dependency ranges; `constraints-verified.txt` records the runtime versions used in local verification. It is not a universal lockfile.

## Quickstart

Validate and execute the built-in orders contract:

```sh
outcomeatlas validate examples/orders/contract.yaml
outcomeatlas run examples/orders/contract.yaml --seed 42
```

The supplied contract uses idempotent retry and requires exactly one effect. The captured seed-42 run in `benchmarks/demo.txt` reports the following results:

| Fault                  | Client results        | Observed effects | Verdict     |
| ---------------------- | --------------------- | ---------------: | ----------- |
| drop_request           | timeout, success      |                1 | effect_once |
| abort_before_commit    | server_error, success |                1 | effect_once |
| drop_response          | timeout, success      |                1 | effect_once |
| in_flight_timeout      | timeout, success      |                1 | effect_once |
| late_response          | timeout, success      |                1 | effect_once |
| interrupt_after_commit | disconnected, success |                1 | effect_once |

To reproduce duplicate effects, copy the example contract to a new file, change `policy: idempotent_retry` to `policy: naive_retry`, then execute the copy. Post-commit response loss now produces duplicate orders and exit code 1.

To reproduce uncertainty, set `observation_strategy: incomplete` in a copy of the original contract. A single visible effect is no longer sufficient to prove uniqueness. For an outstanding operation, use `policy: no_retry`, `observation_window: 0`, and an `in_flight_timeout` scenario.

The remaining built-in fixtures can be executed in the same way:

```sh
outcomeatlas run examples/notifications/contract.yaml --seed 42
outcomeatlas run examples/inventory/contract.yaml --seed 42
```

## What to try next

Use the JSON output for the full evidence journal, and compare the four policies with `outcomeatlas benchmark --seed 42`. A nonzero exit code can be an expected result of an intentionally failing experiment.

---

[Wiki home](Home) · [CLI reference](CLI-Reference) · [Contract reference](Contract-Reference) · [Evidence and verdicts](Evidence-and-Verdicts)
