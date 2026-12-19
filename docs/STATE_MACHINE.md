# Evidence and assurance lifecycle

## Evidence record
`COLLECTED -> VALIDATED -> CORRELATED -> SEALED`

Alternative: `QUARANTINED` for invalid provenance, integrity or schema.

## Assurance evaluation
`PENDING -> PASS | FAIL | UNKNOWN | NOT_APPLICABLE`.

A later independent observation may create a new evaluation revision; do not rewrite the original verdict history.

## Invariants
- Preserve source, hash, schema version, observer identity/method, freshness and causal links.
- PASS requires the declared postcondition and sufficient independent evidence.
- Missing, stale, contradictory or non-independent evidence remains UNKNOWN or FAIL.
- A trace, command ACK, simulator receipt or executor self-attestation is not sufficient physical proof.