# Contract ownership — Evidence Service

Common platform-object vocabulary is owned by [ASI Runtime Core](https://github.com/hippoley/survey-agent-runtime-core/blob/main/contracts/platform-objects.yaml), the canonical contract source in the 14-repository topology. Do not keep a byte-identical local copy.

## Domain-owned contracts

This repository owns: Observer profile, observation provenance, evidence bundle, integrity metadata, conformance report and PASS/FAIL/UNKNOWN verdict schemas.

Domain schemas must be versioned independently, preserve stable cross-plane IDs, and state compatibility/deprecation rules. Consumers pin a version/commit and must not infer authority or physical truth from schema validity.

## Boundary

Common object names do not transfer domain behavior ownership to Runtime Core. This repository remains the authoritative owner of its domain schemas and state machine.
