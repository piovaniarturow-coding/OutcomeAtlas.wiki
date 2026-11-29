# CLI reference

Run these commands from an activated environment in which OutcomeAtlas is installed.

## Commands and exit status

| Command                                             | Purpose                                           |
| --------------------------------------------------- | ------------------------------------------------- |
| `outcomeatlas --help`                               | List commands and usage                           |
| `outcomeatlas --version`                            | Display package version                           |
| `outcomeatlas validate CONTRACT`                    | Parse and validate a YAML contract                |
| `outcomeatlas run CONTRACT --seed 42 --format text` | Execute isolated scenarios                        |
| `outcomeatlas run CONTRACT --format json`           | Emit a structured replay artifact                 |
| `outcomeatlas run CONTRACT --format junit`          | Emit JUnit XML                                    |
| `outcomeatlas replay ARTIFACT --format text`        | Re-execute and compare a compatible JSON artifact |
| `outcomeatlas benchmark --seed 42`                  | Emit comparative benchmark results as JSON        |

The default seed is 42 and the default run/replay format is `text`. Use `--help` on individual commands for their options. Reports are written to standard output; handled errors are written to standard error. A nonzero run exit code does not prevent the report from being emitted.

| Exit code | Meaning                                                      |
| --------: | ------------------------------------------------------------ |
|         0 | No proven violation; unknown absent or allowed               |
|         1 | At least one proven contract violation                       |
|         2 | Unknown with `fail_on_unknown: true`; also used by Typer for command syntax errors |
|         3 | Handled input, runner or replay error                        |

A proven violation takes precedence over an unknown result. The benchmark command returns comparative data rather than treating expected policy failures as a failed contract run.

## Choosing an output format

Use `text` for interactive inspection, `json` for evidence review and replay, and `junit` for CI test reporting. Only JSON artifacts are replay inputs.

---

[Wiki home](Home) · [Getting started](Getting-Started) · [Reports, replay and CI](Reports-Replay-and-CI) · [Troubleshooting](Troubleshooting)
