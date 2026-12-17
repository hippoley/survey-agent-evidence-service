# Component boundary

## Owns

Event history, observations, verification evidence, audit trail, trace correlation, replay and conformance evidence.

## Must not own

- UI presentation
- Product-specific workflows
- Model-specific prompt logic as infrastructure truth
- Silent cross-component state mutation

## Integration principle

Communicate through versioned contracts/events. Cross-service writes require explicit ownership and evidence.
