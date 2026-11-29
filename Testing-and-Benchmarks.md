# Testing and benchmarks

This page preserves the recorded verification results for the initial release. It does not represent a new test execution or a live CI status.

## Verification and reproduction

From the repository root, install the development dependencies and execute:

```sh
python -m pip install -e '.[dev,http]'
python -m pytest -q
python -m coverage run -m pytest -q
python -m coverage report --fail-under=85
ruff check .
mypy src
python -m build
```

Executed in the provided Linux environment with Python 3.13.5. Runtime versions are captured in `constraints-verified.txt`. The project declares Python 3.12+; 3.12 was not available locally. The constraints file pins the installed runtime dependency graph for this environment, not a fully resolved multi-platform development lockfile.

| Check                                                        | Result                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `python -m coverage run -m pytest -q`                        | 384 passed, 1 skipped (Hypothesis module)                    |
| `python -m coverage report --fail-under=85`                  | 97% statement coverage (all package modules)                 |
| 18 base cases, 72 policy/fault/domain cases, 20 replay seeds, exhaustive 256 classifier combinations | Passed as part of the suite                                  |
| Real HTTP loopback disconnect after SQLite commit            | Passed                                                       |
| JSON report replay compared byte-for-byte, JUnit output and terminal demo | Passed                                                       |
| Wheel and sdist via `setuptools.build_meta.build_wheel` and `build_sdist` | Built successfully; `python -m build` unavailable            |
| Wheel installed into a temporary target, CLI version and contract validation | Passed                                                       |
| Hypothesis generative tests, Ruff, mypy                      | Not run locally: tools unavailable and dependency installation failed (no matching distributions from the available package index) |
| GitHub Actions                                               | Configured, not executed on GitHub                           |

The initial implementation was AI-assisted and tested in this environment. No claim of an independent security audit or production readiness is made. The exhaustive Boolean evidence matrix is a deterministic complement to the unexecuted Hypothesis tests, not a claim that those tests passed. CI is configured to run those tools on Python 3.12 and 3.13; verify its results before publishing.

### Benchmark

Command: `outcomeatlas benchmark --seed 42` (locally executed via `PYTHONPATH=src python -m outcomeatlas benchmark --seed 42`). The JSON contains all 72 scenario results, per-policy totals and measured wall-clock durations. Each policy executes 18 isolated cases (three domains times six first-attempt faults), with complete oracle and a 20-tick window. All scenarios require one persistent effect. Timing includes fixture initialization and SQLite operations, on this single machine; it is not API latency, a scalability benchmark or an estimate of production reliability.

| Policy           | No effect | Once | Multiple | Unknown | Violations |
| ---------------- | --------: | ---: | -------: | ------: | ---------: |
| no_retry         |         6 |   12 |        0 |       0 |          6 |
| naive_retry      |         0 |    6 |       12 |       0 |         12 |
| idempotent_retry |         0 |   18 |        0 |       0 |          0 |
| reconcile        |         0 |   18 |        0 |       0 |          0 |

Reconciliation succeeds here because the laboratory can identify pending work and the final oracle is complete. It may terminate without retry on incomplete evidence; see tests for unavailable, incomplete, stale and contradictory observations. The zero unknown count in this particular benchmark is expected given its complete oracle and sufficient window, not a general guarantee.

Raw results are retained in `benchmarks/seed42.json`, `benchmarks/test-results.txt`, `benchmarks/coverage.txt`, `benchmarks/demo.txt` and the sample JSON/JUnit reports. The figures above are the recorded release results, not a fresh test run for this documentation file.

---

[Wiki home](Home) · [Faults and retry policies](Faults-and-Retry-Policies) · [Reports, replay and CI](Reports-Replay-and-CI) · [Security and limitations](Security-and-Limitations)
