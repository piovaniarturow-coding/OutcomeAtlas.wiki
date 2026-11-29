# Roadmap and contributing

The roadmap is exploratory. The features listed as planned are not part of the current implementation.

## Related work and planned extensions

Official materials consulted during implementation (2026-11-29):

- [Jepsen](https://jepsen.io/): distributed-system safety testing and analyses. Overlap: fault histories, independent correctness checking. OutcomeAtlas narrows the workload to correlated application effects after ambiguous client outcomes, with a small declarative contract and CI artifact. This is a complementary workflow, not a new consistency model or a replacement for Jepsen.
- [Toxiproxy](https://github.com/Shopify/toxiproxy): controllable TCP faults. Overlap: dropped/delayed responses and CI testing. Toxiproxy operates at the transport boundary; the current laboratory uses application commit hooks and an effect oracle. A future adapter could combine the two.
- [Temporal](https://docs.temporal.io/activity-definition): durable workflows and activity retries; activities may need idempotency. Overlap: retry ambiguity and duplicate effects. Temporal is a runtime; this project is a test harness for policies and effect contracts.
- [Restate](https://docs.restate.dev/): durable execution, journaled progress and reliable service communication. Overlap: replay and idempotency. OutcomeAtlas checks externally observed fixture effects rather than providing durable execution.
- [MCP tools specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx): protocol for tool invocation and error reporting. An MCP error alone need not establish the absence of an external effect. MCP support is a proposed adapter, not an implemented feature.

The hypothesis is that a lightweight, evidence-first contract makes ambiguous-outcome tests easy to add to application CI. The fixture benchmark tests the mechanics of this idea, not its market novelty, adoption or superiority. A broader survey and external integrations are needed before claiming differentiation beyond the combination demonstrated here.

### Planned work

- Validate the observation contract on a real staging application and independently assess related tools.
- Explore Toxiproxy transport integration and a process-crash fixture with persistent recovery.
- Explore an MCP tool adapter with explicit consent and synthetic effects.
- Add richer multi-source observations, generative histories and history minimization.
- Publish a shared corpus of effect contracts if external users find the model useful.

These are proposals, not implemented features. Prefer upstream contributions if existing tools already meet the use case.

## Contribution workflow and license

Install `.[dev,http]`, run tests and reproduce the affected contract with a fixed seed. Changes to verdict semantics must include negative evidence cases and an explanation of the observation assumptions. Keep fixture payloads synthetic, avoid network dependencies in the core and add tests for any new fault boundary. Run lint, type checking and package build before submitting a pull request. Discuss larger adapter or schema changes in an issue before implementation.

Respect the repository code of conduct and use private vulnerability reporting for security issues. The initial implementation was AI-assisted; its recorded verification results and remaining checks are described in section 11.

OutcomeAtlas is distributed under the Apache License, Version 2.0. See the repository `LICENSE` for the full license text.

---

[Wiki home](Home) · [Architecture and adapters](Architecture-and-Adapters) · [Testing and benchmarks](Testing-and-Benchmarks) · [Security and limitations](Security-and-Limitations)
