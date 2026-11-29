# Security and limitations

Use OutcomeAtlas with isolated synthetic fixtures. The model conclusions are conditional on its observation assumptions.

## Threat boundary and unsupported use cases

Use only disposable fixtures. The CLI has no remote target, URL, shell execution, arbitrary payload or dynamic adapter loading. External target support is intentionally absent; SSRF and redirect policies would be mandatory before adding it. The optional unauthenticated HTTP fixture must remain loopback-only and must never be pointed at existing application data.

YAML is parsed with a restricted SafeLoader subclass, rejecting aliases, duplicate/non-string keys and nesting above 32 levels. Contract input is bounded to 1 MB and replay input to 8 MB. Contract fields are allowlisted; scenarios, attempts, ticks and seed are bounded. SQLite table names come from a fixed map, values are bound parameters. Artifacts are emitted to stdout, so the CLI does not resolve user-selected output paths or extract archives. The report retains synthetic identifiers and fixed event types, not raw request payloads, headers, tokens or exception messages. Do not put secrets in identifiers: identifiers are intentionally preserved for correlation and cannot be reliably recognized as secrets. Validation errors avoid echoing arbitrary input. The Python adapter boundary is trusted code, not a sandbox.

Before a public release, enable private vulnerability reporting in the GitHub repository settings. Report vulnerabilities there once enabled; avoid publishing sensitive exploit details. No security audit or production readiness is claimed.

The runner models faults in-process and only the separate HTTP test verifies a real loopback disconnection. It does not implement process-crash recovery, replicated storage, production traffic interception, external service configuration, MCP or universal exactly-once guarantees. Any certainty is conditional on the accuracy of the oracle and its scope, freshness and quiescence assumptions.

## Before publishing

Enable private vulnerability reporting and review actual CI results. Neither the recorded test results nor the modeled fault coverage constitute an independent security audit.

---

[Wiki home](Home) · [Architecture and adapters](Architecture-and-Adapters) · [Evidence and verdicts](Evidence-and-Verdicts) · [Roadmap and contributing](Roadmap-and-Contributing)
