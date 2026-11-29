# Troubleshooting

Use the following checks to diagnose setup, contract, evidence and replay problems.

## Common symptoms

| Symptom                          | What to check                                                |
| -------------------------------- | ------------------------------------------------------------ |
| `outcomeatlas` command not found | Activate the virtual environment and run `python -m pip install -e .` from the repository root. |
| Invalid contract                 | Verify field names, value types, supported service/operation pairs and unique scenario IDs against the contract schema. |
| `unknown` verdict                | Inspect the JSON observations for incomplete, stale, unavailable, contradictory or non-quiescent evidence. Increase the observation window when pending logical work is the cause. |
| Exit code 1                      | Inspect verdict violations and retry policy. Duplicate effects may be an intentional demonstration. |
| Exit code 2                      | Check `fail_on_unknown` and whether the CLI syntax was accepted. Do not disable the policy merely to hide missing evidence. |
| Replay rejected                  | Use the original unmodified JSON artifact and compatible schema and adapter versions. Terminal and JUnit output are not replay inputs. |
| Development tools unavailable    | Install `.[dev,http]` using an accessible package index. Do not treat skipped checks as successful. |

## Reporting a reproducible issue

Include the package version, Python version, sanitized contract, effective seed, command, exit code and relevant JSON report if available. Do not include secrets in identifiers or attach real application data.

---

[Wiki home](Home) · [CLI reference](CLI-Reference) · [Contract reference](Contract-Reference) · [Security and limitations](Security-and-Limitations)
