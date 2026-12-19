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

## ASI 14-repository target

**Target repository name:** `asi-evidence-service` (the current `survey-agent-*` name is a migration-stage name; repository rename is a separate administrative gate).

**Ownership:** Observer provenance, evidence correlation, assurance verdicts, audit and conformance; not the raw event broker or physical sensor.

This repository remains an independently versioned bounded domain in the 14-repository ASI topology. It is not being folded into a four-plane monolith. See the [canonical 14-repository topology](https://github.com/hippoley/survey-agent-runtime-core/blob/main/docs/ASI/18-fourteen-repository-topology.md).

**Maturity:** architecture/specification unless this README explicitly identifies an executable prototype and its validation evidence. A contract or README does not imply production implementation.
