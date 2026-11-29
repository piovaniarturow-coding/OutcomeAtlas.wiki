# Evidence and verdicts

A verdict is an evidence claim about a correlated persistent effect, not a reinterpretation of a client response.

## Classification rules

An effect is a distinct persistent row in the selected fixture domain, correlated with one logical operation. Attempts are client invocations, not effects. An idempotency key can cause multiple invocations to share one persistent effect. No client status participates in the classifier.

| Evidence condition (first matching row)                      | Verdict         |
| ------------------------------------------------------------ | --------------- |
| Error, stale, untrusted, unverified scope, wrong correlation or contradiction | unknown         |
| At least two distinct IDs from reliable, fresh, scoped evidence | effect_multiple |
| Fewer than two IDs, incomplete snapshot or pending effect-producing work | unknown         |
| Complete, quiescent observation with one ID                  | effect_once     |
| Complete, quiescent observation with zero IDs                | no_effect       |

Completeness means all committed rows in the correlation scope are visible at the observation tick. Freshness means the observation is current for that tick. Quiescence means the logical scheduler has no outstanding effect-producing work in that scope; it is not inferred merely from elapsed time. The observation window is a logical budget, not proof of completion. A response arriving late does not by itself create another effect. The simulated stale/contradictory modes mark evidence explicitly; there is no real replicated database or cross-source reconciliation engine.

Two distinct reliable IDs establish duplication even when more rows may exist. Duplicate appearances of the same ID do not establish duplication. A missing, untrusted or contradictory oracle cannot establish even a lower bound. External adapters must supply and justify these properties; the classifier cannot authenticate a dishonest adapter. A reliable partial observation may retain all visible IDs but does not assert completeness.

The contract supports min_effects (0 or 1), max_effects (1). `no_effect` violates a minimum of one; `effect_multiple` violates the maximum. Unknown is not a proven violation, but can independently fail CI. Exit 0: no proven violation and unknown allowed or absent. Exit 1: proven violation (takes precedence). Exit 2: unknown with fail_on_unknown. Exit 3: handled input/runner/replay error. Typer command-line syntax errors retain its standard exit 2.

## Examples of evidence interpretation

| Observation | Result |
| --- | --- |
| Zero reliable IDs, complete and quiescent | `no_effect` |
| One reliable ID, complete and quiescent | `effect_once` |
| One reliable ID, incomplete | `unknown` |
| Zero reliable IDs, effect-producing work pending | `unknown` |
| Two distinct reliable scoped IDs, incomplete | `effect_multiple` |
| Two appearances of the same ID, incomplete | `unknown` |
| Stale or contradictory observation | `unknown` |

The first six examples assume fresh, trustworthy, correctly scoped evidence without contradiction. An unknown verdict is not a proven violation; the contract can nevertheless require CI to fail on it.

---

[Wiki home](Home) · [Contract reference](Contract-Reference) · [Architecture and adapters](Architecture-and-Adapters) · [Reports, replay and CI](Reports-Replay-and-CI)
