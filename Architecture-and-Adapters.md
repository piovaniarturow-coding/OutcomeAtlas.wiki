# Architecture and adapters

The core runner is an in-process simulator with private SQLite state and a logical scheduler. The optional HTTP fixture is separate.

## Execution model

```mermaid
flowchart LR
    C[Contract YAML] --> R[Scenario runner]
    R --> S[Logical scheduler]
    S --> A[Fixture adapter]
    A --> D[(SQLite effects)]
    A --> X[Client outcome journal]
    D --> O[Read-only oracle]
    O --> V[Conservative classifier]
    C --> V
    X --> J[Report and replay artifact]
    V --> J
```

| Module            | Responsibility                                               |
| ----------------- | ------------------------------------------------------------ |
| `contracts.py`    | Strict input models, YAML loading and bounds                 |
| `runner.py`       | Logical clock, scenario execution, attempts, events and replay |
| `store.py`        | Adapter protocol, SQLite transactions and read-only observation |
| `verdicts.py`     | Conservative evidence classification and invariants          |
| `reporting.py`    | Terminal summaries and JUnit serialization                   |
| `cli.py`          | Commands, JSON output and exit codes                         |
| `benchmark.py`    | Comparative policy experiments                               |
| `http_fixture.py` | Optional local FastAPI fixture                               |

Each run creates a private temporary SQLite file. Each scenario resets the selected domain. A stable correlation ID derives from contract ID, scenario ID and seed. Scenario seeds override the run seed. The seed varies delayed events by zero to two logical ticks. Same-tick ordering follows insertion order. The client timeout and observation window are ticks, not wall-clock seconds.

SQLite uniqueness and transaction boundaries implement atomic deduplication. Orders, outbox records and inventory movement rows have separate table names and fixed synthetic payloads. The inventory fixture models movements, not an entire stock accounting system. No network is used by the runner. The optional FastAPI fixture is a separate interface, not the runner transport. Its controlled exception may produce HTTP 500; only the socket integration test asserts an actual disconnected HTTP exchange.

## Adapter interface

`outcomeatlas.store.Adapter` is a Python structural protocol with `version`, `capabilities`, `invoke`, `observe`, and `reset`. The built-in SQLite adapter supports a transactional effect, an optional atomic deduplication key and a read-only oracle.

`invoke(correlation_id, key, abort=False)` returns whether the fixture transaction committed. `observe(correlation_id, tick, quiescent, mode, evidence_id)` returns typed evidence; it does not receive a client response. `reset()` clears the private fixture. The runner uses explicit fault points and supplies quiescence from its own logical scheduler, so replacing the fixture with a remote service is not safe without a new scheduler/observation contract. Custom Python code is trusted and must be wired by a developer; YAML cannot import adapters or select arbitrary targets.

For an optional local ASGI experiment, install `.[http]` and create an app using `create_app(Path('private-fixture.db'), 'orders')` in a trusted script. If serving it with Uvicorn, bind to `127.0.0.1`; do not expose the unauthenticated fixture. App creation resets the supplied fixture database, so use a new disposable path. The endpoint accepts only bounded synthetic identifiers and a controlled response-interruption flag.

---

[Wiki home](Home) · [Faults and retry policies](Faults-and-Retry-Policies) · [Evidence and verdicts](Evidence-and-Verdicts) · [Security and limitations](Security-and-Limitations)
