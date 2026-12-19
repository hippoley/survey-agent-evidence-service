# Component boundary — ASI Evidence Service

## Owns
- Evidence envelopes, provenance, integrity metadata and retention/retrieval references.
- Observer identity/profile, method, freshness, independence and common-mode risk metadata.
- Correlation of command intent, executor receipt, event journal records and independent observations.
- Assurance evaluation and explicit PASS, FAIL, UNKNOWN or NOT_APPLICABLE verdicts.
- Audit and reproducible conformance report formats.

## Must not own
- MQTT/event transport or raw high-frequency telemetry broker.
- Canonical operational state projection.
- Physical sensor/observer hardware or device command dispatch.
- Executor self-attestation as independent proof.
- Memory database or workflow engine.

## Integration contracts
- Consume independent observer profiles such as WindowPilot and execution/reference evidence from AECI.
- Preserve source IDs, hashes, schema versions, causal links, observer provenance and UNKNOWN reasons.
- A trace, ACK, simulator receipt or signed statement is evidence material, not automatic proof of physical effect.

## Core invariant
The executor cannot be its own independent verifier. Missing, stale or contradictory evidence remains UNKNOWN or FAIL; never silently promote it to PASS.