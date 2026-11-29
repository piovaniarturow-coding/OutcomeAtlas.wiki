# OutcomeAtlas Wiki

OutcomeAtlas is a local laboratory for testing what happens to persistent application effects when a client cannot tell whether an operation succeeded. This Wiki covers the 0.1.0 release (contract and report schema version 1).

## Start here

If you are evaluating the project for the first time, follow [Getting started](Getting-Started), then read [Evidence and verdicts](Evidence-and-Verdicts) to understand why a timeout or successful response is not enough to establish the number of committed effects.

## Documentation index

| Page | Contents |
| --- | --- |
| [Getting started](Getting-Started) | Install the CLI and run your first experiments. |
| [CLI reference](CLI-Reference) | Commands, formats and exit codes. |
| [Contract reference](Contract-Reference) | YAML schema, fields and examples. |
| [Faults and retry policies](Faults-and-Retry-Policies) | Modeled faults and client retry behavior. |
| [Architecture and adapters](Architecture-and-Adapters) | Execution model, storage and extension boundary. |
| [Evidence and verdicts](Evidence-and-Verdicts) | Oracle assumptions and classification rules. |
| [Reports, replay and CI](Reports-Replay-and-CI) | Artifacts, deterministic replay and pipeline behavior. |
| [Testing and benchmarks](Testing-and-Benchmarks) | Recorded checks, reproducibility and policy comparison. |
| [Security and limitations](Security-and-Limitations) | Safe usage and unsupported guarantees. |
| [Troubleshooting](Troubleshooting) | Diagnose common errors and unknown results. |
| [Roadmap and contributing](Roadmap-and-Contributing) | Related work, proposed extensions and contribution workflow. |

## What OutcomeAtlas does

A client can time out even when a remote operation has already committed. Retrying an order creation without deduplication may create a second order; refusing to retry may leave an operation incomplete if the failure occurred before the commit.

OutcomeAtlas separates three concepts: the client's perceived result, the number of invocations, and the number of distinct persistent effects. A read-only SQLite oracle supplies evidence independently of client responses. A conservative classifier produces one of four verdicts: `no_effect`, `effect_once`, `effect_multiple`, or `unknown`.

The initial release includes six modeled fault boundaries, four client policies, three isolated fixture domains, declarative YAML contracts, terminal/JSON/JUnit reports and deterministic replay. It is a test harness, not a production retry engine, a network proxy or a universal exactly-once verification system.

| Fixture         | Operation              | Persistent effect                             |
| --------------- | ---------------------- | --------------------------------------------- |
| `orders`        | `create_order`         | Synthetic order row                           |
| `notifications` | `enqueue_notification` | Synthetic outbox record; no messages sent     |
| `inventory`     | `move_inventory`       | Synthetic movement row; no real stock changes |

## Release scope

The documentation describes the initial local fixture implementation. Proposed integrations are identified separately in [Roadmap and contributing](Roadmap-and-Contributing). See [Testing and benchmarks](Testing-and-Benchmarks) for recorded verification and outstanding checks. OutcomeAtlas is licensed under Apache-2.0.
