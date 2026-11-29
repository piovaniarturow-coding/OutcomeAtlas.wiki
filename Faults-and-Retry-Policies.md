# Faults and retry policies

The laboratory deliberately separates the fault boundary from the policy that reacts to the client outcome.

## Modeled faults

| First-attempt fault    | Controlled behavior                                          |
| ---------------------- | ------------------------------------------------------------ |
| drop_request           | No handler invocation; client timeout                        |
| abort_before_commit    | Insert inside transaction, then rollback; client error       |
| drop_response          | Commit; suppress modeled response; client timeout            |
| in_flight_timeout      | Schedule commit beyond deadline; client times out while work remains pending |
| late_response          | Commit immediately; schedule discarded late response beyond deadline |
| interrupt_after_commit | Commit; modeled handler interruption before response         |

Subsequent attempts are fault-free in v1. The scheduler records event order, attempts, observations and reconciliation decisions. An expired window discards future modeled events when the isolated run ends; the report explicitly remains unknown if an effect is pending. This does not cancel a real remote operation.

Policies: no retry stops after attempt one; naive retry issues another request after non-success; idempotent retry reuses a correlation-scoped key; reconcile observes before retrying and only retries on proven no_effect. It stops on unknown or observed effects. Reconciliation is safe in this model because a complete, quiescent zero observation excludes future work in the isolated scope. That assumption must not be copied blindly to production.

## Policy summary

| Policy | Decision after non-success |
| --- | --- |
| `no_retry` | Stop after the first invocation. |
| `naive_retry` | Invoke again, subject to the attempt limit. |
| `idempotent_retry` | Retry with a reused correlation-scoped deduplication key. |
| `reconcile` | Observe first; retry only if `no_effect` is established. |

## Why the commit boundary matters

With `drop_response`, a committed row may already exist when a client sees a timeout. With `drop_request`, no handler runs on the first attempt. The client can observe the same status in both situations, but the safe action depends on the persistent evidence and the deduplication mechanism. In-flight work adds another source of uncertainty: a zero-row snapshot may not establish that no effect will occur.

---

[Wiki home](Home) · [Contract reference](Contract-Reference) · [Evidence and verdicts](Evidence-and-Verdicts) · [Testing and benchmarks](Testing-and-Benchmarks)
