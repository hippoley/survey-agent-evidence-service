# asi-evidence-service — ASI alignment

**New target repository:** `hippoley/asi-evidence-service` (separate destination to be created). **Migration source:** `hippoley/survey-agent-evidence-service`. Transfer this source's Git history, domain docs, contracts, tests, CI and relevant decisions into the new target; do not rename this source in place. Retire the source only after destination acceptance and backup verification.

**Target repository name:** `asi-evidence-service` (the current `survey-agent-*` name is retained only during the migration window). This is one independently versioned bounded domain in the 14-repository ASI topology.

This repository is one implementation boundary inside the technology-neutral **Autonomous Systems Infrastructure (ASI)** program. The canonical architecture, 2026–2030 radar, shared definitions and decision log live in [asi-runtime-core/docs/ASI](https://github.com/hippoley/asi-runtime-core/tree/main/docs/ASI).

## Mission

Own evidence envelope, append-only event records, audit, trace correlation, observer provenance, replay and conformance reports.

## Owned semantics

Evidence supports claims but does not automatically make them true. Distinguish executor from observer; record observer method, freshness, independence and common-mode risk. Preserve raw source reference, hashes, schema version, causal IDs and UNKNOWN reasons.

## Minimum conformance probes

- executor self-attests
- observer stale
- signed false claim
- missing interval
- contradictory sensor
- evidence overwritten during recovery
- trace exists but effect unproved.

## Shared rules

- Keep model/runtime/provider details replaceable.
- Keep identity and policy outside model-generated instructions.
- Preserve stable causal identifiers across service boundaries.
- Represent PASS, FAIL and UNKNOWN explicitly.
- Keep state, memory, trace and evidence semantically distinct.
- A fixture is not a real integration; a real integration is not independent reproduction.
- Do not silently turn missing evidence into success.

## Implementation status

This document defines intended ownership and acceptance direction. It does not claim that the behavior is implemented or tested. Record actual implementation, test output and evidence separately.
