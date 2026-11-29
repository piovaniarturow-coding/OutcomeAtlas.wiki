# Contract reference

A contract declares the operation under test, the client policy, the observation assumptions and the effect-count invariant.

## Schema version 1

Contracts are strict versioned YAML mappings. The JSON schema is available at `spec/contract.schema.json`. Unknown fields, duplicate keys, aliases, invalid service/operation combinations and duplicate scenario IDs are rejected.

Example minimal contract:

```yaml
schema_version: 1
id: orders_demo
service: orders
operation: create_order
policy: idempotent_retry
observation_strategy: complete
timeout: 2
observation_window: 20
max_attempts: 2
min_effects: 1
max_effects: 1
fail_on_unknown: true
scenarios:
  - id: response_lost
    fault_point: drop_response
  - id: operation_pending
    fault_point: in_flight_timeout
    delay_ticks: 5
```

### Contract fields

| Field                  | Default          | Accepted values / constraints                                |
| ---------------------- | ---------------- | ------------------------------------------------------------ |
| `schema_version`       | `1`              | Version 1 only                                               |
| `id`                   | Required         | Identifier, 1–64 ASCII letters, digits, underscores or hyphens |
| `service`              | Required         | `orders`, `notifications`, `inventory`                       |
| `operation`            | Required         | Must match the selected service (see overview)               |
| `effect_key`           | `correlation_id` | Only `correlation_id`                                        |
| `observation_strategy` | `complete`       | `complete`, `incomplete`, `unavailable`, `contradictory`, `stale` |
| `policy`               | `no_retry`       | `no_retry`, `naive_retry`, `idempotent_retry`, `reconcile`   |
| `timeout`              | `2`              | 1–1000 logical ticks                                         |
| `observation_window`   | `20`             | 0–1000 logical ticks                                         |
| `max_attempts`         | `2`              | 1–5 invocations, including the initial attempt               |
| `min_effects`          | `1`              | 0 or 1                                                       |
| `max_effects`          | `1`              | 1 only                                                       |
| `fail_on_unknown`      | `true`           | Boolean                                                      |
| `scenarios`            | Required         | 1–128 scenarios                                              |

### Scenario fields

| Field         | Default  | Purpose                                          |
| ------------- | -------- | ------------------------------------------------ |
| `id`          | Required | Unique identifier within the contract            |
| `fault_point` | Required | One of the six modeled fault points              |
| `policy`      | Inherit  | Override the contract policy                     |
| `observation` | Inherit  | Override the observation strategy                |
| `seed`        | Inherit  | Override the run seed; unsigned 32-bit integer   |
| `delay_ticks` | `5`      | 1–1000 ticks; used for delayed commits/responses |

Logical ticks are not seconds. Seeds are integers from 0 to 4294967295. The current schema supports minimum zero or one and maximum one effect; arbitrary business invariants are not implemented.

## Supported service and operation pairs

| Service | Operation |
| --- | --- |
| `orders` | `create_order` |
| `notifications` | `enqueue_notification` |
| `inventory` | `move_inventory` |

The schema file is `spec/contract.schema.json` in the main repository. Use `outcomeatlas validate CONTRACT` before running a new contract.

---

[Wiki home](Home) · [Faults and retry policies](Faults-and-Retry-Policies) · [Evidence and verdicts](Evidence-and-Verdicts) · [CLI reference](CLI-Reference)
