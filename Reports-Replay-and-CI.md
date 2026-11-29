# Reports, replay and CI

Reports preserve the difference between observed client outcomes, persistent evidence and contract violations.

## Artifacts and replay

```sh
mkdir -p artifacts
outcomeatlas run examples/orders/contract.yaml --seed 42 --format json > artifacts/run.json
outcomeatlas replay artifacts/run.json
outcomeatlas run examples/orders/contract.yaml --seed 42 --format junit > artifacts/junit.xml
```

A JSON report includes the schema and adapter versions, run seed, embedded contract and per-scenario results. Each result includes its correlation ID, effective seed and policy, client attempts, logical timeline, observations and verdict. Verdict evidence references connect the classification to the oracle observation. The terminal table is a summary; use JSON for the complete journal. The report schema is in `spec/report.schema.json`.

JUnit represents each scenario as a test case and includes its structured result. Proven violations and disallowed unknowns become failures; allowed unknowns become skipped cases. In a CI job, retain the report even if the command exits nonzero. The repository includes `.github/workflows/ci.yml` for package checks and tests.

Replay validates the schema and adapter version, reruns the embedded contract and seed, and compares the entire structured report including decisions. No timestamps or random run UUIDs are included. Replay is re-execution, not forensic authentication of a report. Results are not portable across incompatible adapter implementations. SQLite errors propagate to the runner or become unavailable observations.

## Example CI step

The following illustrative GitHub Actions steps assume Python and OutcomeAtlas are already installed. They are an example integration, not the repository's existing workflow.

```yaml
- name: Run effect contract
  run: |
    mkdir -p artifacts
    outcomeatlas run examples/orders/contract.yaml --seed 42 --format junit > artifacts/junit.xml
- name: Upload effect test report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: outcomeatlas-junit
    path: artifacts/junit.xml
```

The first step retains the CLI's exit status; the upload step runs even if the contract fails. This example has not been executed as part of this documentation preparation.

---

[Wiki home](Home) · [CLI reference](CLI-Reference) · [Evidence and verdicts](Evidence-and-Verdicts) · [Testing and benchmarks](Testing-and-Benchmarks)
