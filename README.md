# Agent Evidence Service

> Private component of the Agent Platform infrastructure.

## Mission

Event history, observations, verification evidence, audit trail, trace correlation, replay and conformance evidence.

## Non-goals

- No frontend/UI ownership.
- No business-domain-specific agent logic.
- No hidden authorization decisions inside LLM prompts.
- No coupling to one model vendor.

## Core design rule

Probabilistic intelligence may decide; deterministic infrastructure must persist, authorize, execute, recover, verify and prove.

## Platform objects

```text
AgentDefinition
AgentInstance
Session
Task
Run
Action
Observation
State
Capability
Policy
Evidence
```

## Required qualities

- Explicit state machine
- Idempotent external operations where possible
- Stable operation IDs
- OpenTelemetry trace correlation
- Versioned contracts
- Replayable evidence
- Cloud/edge safe semantics
- Model/provider independence

## P0 acceptance

1. Public contract documented.
2. State transitions testable.
3. Failure/retry semantics explicit.
4. Identity/policy boundary explicit.
5. Evidence emitted for every externally visible transition.

## Status

Scaffold only. Implementation intentionally starts from contracts and conformance tests.
